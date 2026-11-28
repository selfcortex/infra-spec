# Карта инфраструктуры: ai-compose + llm-gateway + websearch + RAG + Dify

> Личный документ (gitignored). Дата: 2026-11-27.
> Спецификация LLM-шлюза — `gateway.md`. Правила работы ИИ-агента — `rules.md`.
> Все порты, сети и потоки проверены по живым compose-файлам и `docker network inspect`,
> а не по памяти.

---

## 0. Хост

| Что | Значение |
|---|---|
| ОС | CachyOS (Linux), Docker 29.10.0, Compose v5.8 |
| CPU / RAM | 12 cores / 31 GiB |
| GPU | RX 6800 XT, ROCm gfx1030 — занята основной моделью 27B |
| IP | LAN: `192.168.1.215` (в .env стеков как `LAN_IP`), localhost `127.0.0.1`; Tailscale: `tailscale0` (mesh) |
| Модели | `/mnt/AI/models/bge-m3-q8_0.gguf` (~605 MiB), GGUF Qwen 3.8 27B (ai-compose) |

Четыре репозитория, пять compose-стеков, один хост:

| Стек | Каталог | Git-remote | Назначение |
|---|---|---|---|
| **ai-compose** | `~/ai-compose` | `selfcortex/local-llm-grafana-prometheus` | LLM-сервер (llama.cpp, GPU) + весь мониторинг (Prometheus, Grafana, node-exporter) |
| **llm-gateway** | `~/llm-gateway` | `selfcortex/llm-gateway` | Единая точка входа LLM: strict-auth, токен-бюджет, аудит (см. `gateway.md`) |
| **RAG** | `/mnt/GameLinux/RAG` | `selfcortex/RAG-local` | Векторный поиск по докам: rag-core (MCP) + Qdrant + CPU-эмбеддер bge-m3 + реранкер |
| **websearch** | `~/websearch` | `selfcortex/websearch-local-LLM` | Веб-поиск для агентов: SearXNG (метапоиск) + Crawl4AI (страница → markdown) |
| **Dify** | `/mnt/GameLinux/dify` | — (свой стек, отдельного репо нет, ADR-013) | Индексация документов (в т.ч. PDF) с GUI (см. §12) |

---

## 1. Общая схема

```
                         ХОСТ 192.168.1.215 (CachyOS, 12c/31G, RX 6800 XT)

 ┌─────────────────────────── ПОЛЬЗОВАТЕЛЬ / СЕТИ ───────────────────────────┐
 │  Браузер LAN:  Grafana :3000 · LLM API :8088 (Chatbox и др., через llm-gateway)│
 │               · Dify GUI :8888                                             │
 │  Локально:     LLM API 127.0.0.1:8088 · RAG 127.0.0.1:8090                │
 │                SearXNG 127.0.0.1:8081 · Crawl4AI 127.0.0.1:11235          │
 └───────────────────────────────────────────────────────────────────────────┘

 ┌────────────── A. ОПЕНКОД (агент, на хосте) ───────────────────────────────┐
 │                                                                            │
 │   opencode ──MCP /mcp (Bearer, {file:secrets/rag_api_key})──┐              │
 │        │                                                    │              │
 │        ├──LLM: http://127.0.0.1:8088/v1 (virtual key)───────┼──► llm-gateway│
 │        └──shell curl (SearXNG JSON → Crawl4AI)──────────────┼──► websearch│
 └─────────────────────────────────────────────────────────────┼─────────────┘
                                                               │
        ┌──────────────────────────────────────────────────────┘
        ▼
 ╔══════════════════ ai-net (external bridge, общая точка стыка) ══════════╗
 ║                                                                          ║
 ║   ┌─────────────┐   DNS "rag-core"    ┌──────────────────────────────┐  ║
 ║   │ rag-core    │◄────────────────────│ llama-prometheus             │  ║
 ║   │ (RAG)       │  GET /metrics       │ (ai-compose)  :9090          │  ║
 ║   └──┬──────┬───┘  (анонимно)         └──────────────────────────────┘  ║
 ║      │      │      DNS "llama" (алиас в compose, жив)                      ║
 ║      │      └────────────────► llama-qwen27b :8080 (внутри ai-net)         ║
 ║      │                                                      ▲              ║
 ║      │                                                      │ Bearer llama_api_key      ║
 ║   ┌──┴───────┐                                              │              ║
 ║   │llm-gateway│ :8088 (host 127.0.0.1 + LAN)                │              ║
 ║   │virtual key│──► подмена ключа → llama                    │              ║
 ║   └────┬─────┘                                              │              ║
 ║        │ Bearer <виртуальный ключ>                           │              ║
 ╚════════╩═════════════════════════════════════════════════════╪════════════╝
        │                                                       │
        │ rag-net (internal: true — нет хоста, нет интернета)   │ ai-compose_default
        ▼                                                       ▼
 ┌──────────────────────┐                        ┌────────────────────────────┐
 │ rag-embedder :8081   │                        │ llama-qwen27b (llama.cpp)  │
 │ bge-m3 q8_0, CPU     │                        │ Qwen 3.8 27B, ROCm/GPU     │
 └──────────────────────┘                        │ внутри ai-net, без портов  │
 ┌──────────────────────┐                        └────────────────────────────┘
 │ rag-qdrant :6333     │   volume, Bearer-ключ внутри
 └──────────────────────┘
```

---

## 2. Сети Docker

| Сеть | Тип | Кто создал | Участники | Зачем |
|---|---|---|---|---|
| `ai-net` | external bridge | `make init` в RAG (`docker network create ai-net`), все стеки объявляют её `external: true` | `rag-core`, `rag-reranker`, `llama-qwen27b` (алиас **`llama`**, уже прописан в compose ai-compose), `llama-prometheus`, **`llm-gateway`** | Единственная общая точка стыка: Prometheus → rag-core/gateway (скрейп), `llm-gateway` → llama (upstream) |
| `ai-compose_default` | bridge | compose ai-compose | llama-qwen27b, llama-node-exporter, llama-prometheus(-init), llama-grafana | Внутренняя жизнь стека: prometheus → node-exporter/llama-server по имени сервиса; grafana → prometheus:9090 |
| `rag_rag-net` | bridge, **`internal: true`** | compose RAG | rag-embedder, rag-qdrant, rag-core | `internal: true` = **нет маршрута наружу**: embedder и qdrant физически недоступны с хоста и из интернета, не могут сами выйти в интернет. rag-core — мост (он же на ai-net) |
| `websearch_search-net` | bridge | compose websearch | searxng, crawl4ai | Изолированный стек; наружу торчат только 127.0.0.1-порты |

Доступность по сетям:

```
                 ai-net    rag-net    ai-compose_def    search-net    dify_default
rag-core           ✔          ✔           —                —              ✔
rag-embedder       —          ✔           —                —              ✔ (alias embedder)
rag-qdrant         —          ✔           —                —              —
rag-reranker       ✔          ✔           —                —              ✔ (alias reranker)
llama-qwen27b      ✔ (llama)  —           ✔                —              —
llm-gateway        ✔          —           —                —              —
llama-prometheus   ✔          —           ✔                —              —
llama-grafana      —          —           ✔                —              —
llama-node-exp.    —          —           ✔                —              —
searxng            —          —           —                ✔              —
crawl4ai           —          —           —                ✔              —
dify-* (16 шт.)    —          —           —                —              ✔
```

Вывод: websearch полностью обособлен (агент достает его только через localhost-порты).
RAG-векторная часть (embedder/qdrant) закрыта internal-сетью. Общие окна наружу:
`8088` (llm-gateway, клиенты LLM), `8888` (Dify GUI, только LAN), `3000` (Grafana, только LAN),
`8090` (RAG, только localhost).

---

## 3. Контейнеры, порты, образы

### 3.1 ai-compose (`~/ai-compose`)

| Контейнер | Образ (pinned) | Порты | Аутентификация | Роль |
|---|---|---|---|---|
| `llama-qwen27b` | `ghcr.io/ggml-org/llama.cpp@sha256:6da04cde…` (ROCm) | **не опубликован** (снят в compose; `run.sh` перезапущен — `:8080` на хосте не слушается) | API-ключ `llama_api_key` — только `llm-gateway` + Prometheus | LLM: Qwen 3.8 27B, GPU, MTP, KV-квант, mmproj (vision); клиенты ходят только через `llm-gateway:8088` |
| `llm-gateway` | `ghcr.io/agentgateway/agentgateway@sha256:60216aa…` (v1.7.0, standalone) | `127.0.0.1:8088` + `192.168.1.215:8088` → 4000 (внутренние `:15000` admin, `:15020` stats, `:15021` readiness — не публикуются) | API-ключи клиентов (в конфиге только `sha256:<hash>`); upstream `llama_api_key` из файла read-only | Единая точка входа LLM: strict auth, модельная allowlist, токен-бюджет, аудит SQLite, passthrough SSE, метрики Prometheus |
| `llama-node-exporter` | `prom/node-exporter:v1.12.1@sha256:1b4e44…` | нет (только сеть стека, 9100) | нет | Метрики хоста: CPU/RAM/диски/сеть |
| `llama-prometheus` | `prom/prometheus:v3.16.0@sha256:e04987…` | нет (только сеть стека, 9090; снаружи — через Grafana proxy или docker) | сам без; скрейпит с ключами (см. §4) | TSDB: retention 2d + 2GB, read_only rootfs, cap_drop ALL |
| `llama-prometheus-init` | тот же prometheus | — | — | one-shot: `chown 65534:65534 /data` |
| `llama-grafana` | `grafana/grafana:13.3.1@sha256:0615ec…` | `192.168.1.215:3000` → 3000 (только LAN, не 0.0.0.0) | admin из `GRAFANA_USER/PASSWORD` (.env) | UI: дашборды из `grafana/dashboards/*.json`, datasource `prometheus` (uid `prometheus`) → `http://prometheus:9090` |

Volumes: `prom-data`, `grafana-data`. Секреты: `~/ai-compose/secrets/llama_api_key`
(монтируется и в llama-server, и в prometheus — один ключ на оба конца скрейпа).

### 3.2 RAG (`/mnt/GameLinux/RAG`)

| Контейнер | Образ (pinned) | Порты | Аутентификация | Роль |
|---|---|---|---|---|
| `rag-embedder` | тот же ROCm-образ llama.cpp, `--embeddings -ngl 0 -c 8192 -b 2048 -ub 4096` | rag-net + dify_default (алиас `embedder`, §12): 8081 | **нет** (internal-сеть = недосягаем снаружи) | bge-m3 q8_0 на CPU: 1024-dim, кросс-лингва |
| `rag-qdrant` | `qdrant/qdrant@sha256:d2775927…` | только rag-net: 6333 | Bearer-ключ даже внутри (`QDRANT__SERVICE__API_KEY_FILE` → `secrets/qdrant_api_key`) | Векторная БД, collection `docs`, volume |
| `rag-core` | `rag-core:local` (собственный Dockerfile: `python:3.12-slim@sha256:5e2bdb…`, pinned pip) | `127.0.0.1:8090` → 8090 | Bearer `secrets/rag_api_key` — **только на `/mcp*`**; `/metrics` анонимный; `/search`, `/ingest` — с ключом | Оркестратор: FastAPI + MCP v2 + очередь + chunker |
| `rag-reranker` | `reranker:local` (собственный Dockerfile: `python:3.12-slim`, FastAPI + CrossEncoder) | `127.0.0.1:8091` → 8091; rag-net + ai-net + dify_default (алиас `reranker`) | Bearer `secrets/rerank_api_key` — все роуты кроме `/health` | bge-reranker-v2-m3, CPU; формат `query`/`documents`/`top_n` → `results[].relevance_score` |

Volumes: `rag_state` (state.json: path → mtime/hash), volume qdrant.
Korpus-маунты (read-only): `/corpus/ai-compose` ← `~/ai-compose`, `/corpus/rag` ← `/mnt/GameLinux/RAG`.
Pinned pip: fastapi 0.165.0, uvicorn 0.54.0, **mcp 2.3.0**, qdrant-client 1.20.0, httpx 0.28.1.

### 3.3 websearch (`~/websearch`)

| Контейнер | Образ | Порты | Аутентификация | Роль |
|---|---|---|---|---|
| `searxng` | `searxng/searxng:latest` | `127.0.0.1:8081` → 8080 | `SEARXNG_SECRET` (.env); JSON-формат включён (`formats: html, json`) | Метапоиск: Google, Bing, DuckDuckGo, Startpage, Qwant + GitHub, StackOverflow |
| `crawl4ai` | `unclecode/crawl4ai:latest` | `127.0.0.1:11235` | `Authorization: Bearer $CRAWL4AI_API_TOKEN` (.env); mem_limit 3g, shm 1g | Headless-браузер: URL → markdown для LLM |

Свой `.env`: `SEARXNG_SECRET`, `CRAWL4AI_API_TOKEN`.

### 3.4 Сводная таблица портов

| Порт (хост) | Бинд | Сервис | Протокол | Кто ходит |
|---|---|---|---|---|
| `8080` | **не опубликован** (снят в compose, `run.sh` перезапущен — порт на хосте не слушается) | llama-server | OpenAI-совместимый HTTP API, Bearer | только внутри `ai-net` (`llm-gateway`) и `run.sh` (`docker compose exec`) |
| `8088` | 127.0.0.1 + `192.168.1.215` | llm-gateway | OpenAI-совместимый HTTP API, общий клиентский Bearer | все клиенты LLM (LAN и локально) |
| `3000` | `192.168.1.215` | Grafana | HTTP, basic auth | браузер с LAN |
| `8888` | `192.168.1.215` | dify-nginx (Dify GUI) | HTTP | браузер с LAN (§12) |
| `8090` | **только 127.0.0.1** | rag-core | MCP streamable-HTTP `/mcp` + REST `/search` `/ingest` `/health` `/metrics` | opencode (MCP); человек (curl/Makefile); Prometheus (через ai-net, без хост-порта) |
| `8091` | **только 127.0.0.1** | rag-reranker | HTTP REST `/rerank` `/health`, Bearer | rag-core (через rag-net/ai-net); Dify (через dify_default, alias `reranker`); человек |
| `8081` | **только 127.0.0.1** | SearXNG | HTTP, JSON API | агент (curl), человек |
| `11235` | **только 127.0.0.1** | Crawl4AI | HTTP, Bearer | агент (curl), человек |
| `9090` | не опубликован | Prometheus | HTTP | только grafana (proxy) и docker exec |
| `9100` | не опубликован | node-exporter | Prometheus text | только prometheus |
| `8081` (в rag-net) | не опубликован | rag-embedder | llama.cpp embeddings API | только rag-core |
| `6333` (в rag-net) | не опубликован | rag-qdrant | gRPC/REST | только rag-core |

`~/llm-gateway`: standalone agentgateway v1.7.0 в `ai-net`, одна модель
`qwen-27b` через `http://llama:8080/v1`. Prometheus скрейпит `gateway:15020`
через `targets/gateway.yml`; Grafana — дашборд `gateway` в папке `llama.cpp`.
Подробная спецификация шлюза — `gateway.md`.

---

## 4. Поток A: агент → RAG (MCP) — «запомни/найди в наших доках»

```
opencode (агент)
   │  HTTP POST http://127.0.0.1:8090/mcp
   │  Headers: Authorization: Bearer <secrets/rag_api_key>   (опencode подставляет из файла {file:...})
   │  Accept: application/json, text/event-stream
   ▼
rag-core (FastAPI)
   │  1) handshake: initialize → заголовок Mcp-Session-Id → notifications/initialized
   │  2) tools/call  search(query, k, source=all|qdrant|dify, path?)
   │
   │  а) embed: POST http://embedder:8081 (rag-net, без ключа)
   │       llama.cpp --embeddings, bge-m3, CPU → вектор 1024-dim (~10-30 мс на чанк)
   │  б) кандидаты: Qdrant /collections/docs (20 шт.) + каждый датасет Dify:
   │       weaviate (dify_default): POST /v1/search/{Vector_index_*_Node}/near-vector
   │       Bearer <secrets/weaviate_api_key>, по 10 на класс (без score, best-first)
   │  в) rerank: POST http://reranker:8091/rerank (rag-net, Bearer <secrets/rerank_api_key>)
   │       bge-reranker-v2-m3, CPU → топ-k с relevance_score
   ▼
ответ агенту: [ {score, source, text, path/section/lines (qdrant)
                 | dataset_id/document_id/chunk_index (dify)}, … ]
```

Тайминги: embed ~10-20 мс; **итог ~1-3 с/запрос** (реранкер на CPU, батч ≤60 чанков;
без реранкера — ~25 мс). Fallback при падении реранкера: топ-k из каждого стора
без реранжирования (qdrant по score, dify best-first).

Инструменты MCP: `search(query, k, source, path)` (гибрид qdrant+dify, с rerank),
`list_collections` (qdrant-коллекции + классы датасетов Dify),
`get_document(path)` (полный текст файла; кириллические имена работают).
REST-дубли для человека: `POST /search` (Makefile `make search`), `POST /ingest` (Makefile `make ingest`).

**Индексация** (отдельный поток, по требованию, не в MCP-пути):
```
make ingest → POST /ingest → rag-core:
  для каждого .md в /corpus/*:
    state.json: mtime/hash не изменился → skip
    иначе: chunker (блоки по заголовкам/абзацам, ~2000 символов, overlap 1/3,
            fence/таблицы не режутся, breadcrumb «path > Section»)
    → embedder (батчами EMBED_BATCH=16) → qdrant: delete_by_path + upsert
    → point id = UUID(sha256(path+'\0'+body)[:16]) — детерминированный, idempotent
```
Корпус (3 корня): `ai-compose/` (3 файла) + `RAG/` (2) + `infra-docs/` (8) = 13 файлов,
~326 точек. Автообновление: systemd-таймер `rag-sync.timer` гоняет `make ingest`
каждые 10 минут (юниты в RAG: `systemd/rag-sync.{service,timer}`); на полном
рескане удаляются точки удалённых/переименованных файлов
(`ingest_stale_files_total`).

**Важно:** в MCP-пути rag-core **никогда не звонит в llama-server** — только в embedder.
Модель (агент) сама решает, когда искать; генерация ответа — дело LLM.

---

## 5. Поток B: агент → websearch — «найди в интернете»

```
opencode (агент, через shell/curl — MCP-сервера у websearch нет)
   │
   ├─1─► GET/POST http://127.0.0.1:8081/search?q=...&format=json
   │      SearXNG → агрегирует Google/Bing/DDG/Startpage/Qwant (+GitHub, SO)
   │      ◄── JSON: список результатов с URL
   │
   ├─2─► POST http://127.0.0.1:11235/crawl
   │      Authorization: Bearer $CRAWL4AI_API_TOKEN
   │      {"urls": ["https://…"]} → headless-браузер рендерит страницу
   │      ◄── markdown страницы
   │
   └─3─► markdown в контекст LLM → агент отвечает
```

Типовой пайплайн: `SearXNG /search` → URL → `Crawl4AI /crawl` → markdown.
Стек обособлен: не на ai-net, не мониторится, наружу только localhost.

---

## 6. Поток C: мониторинг — кто кого скрейпит

```
llama-prometheus (:9090, в ai-compose_default И на ai-net)
   │  scrape_interval 15s, retention 2d/2GB
   │
   ├─ job "node" ──► node-exporter:9100        (ai-compose_default, без auth)
   │                 CPU/RAM/диски/сеть хоста
   │
   ├─ job "llama" ──► llama-server:8080        (ai-compose_default, file_sd targets/llama.yml)
   │                 Bearer <secrets/llama_api_key> (credentials_file, перечитывается
   │                 на каждый скрейп — ротация ключа без reload)
   │                 токены/s, VRAM, KV-cache, слоты
   │
   ├─ job "rag" ────► rag-core:8090            (через ai-net! file_sd targets/rag.yml)
                     без auth (/metrics анонимный, ключ только на /mcp)
                     search_total, embed_seconds, ingest_*, queue_size
   │
   └─ job "gateway" ─► gateway:15020           (через ai-net! file_sd targets/gateway.yml)
                     без auth (stats-порт не требует ключа)
                     agentgateway_requests_total, ..._gen_ai_client_token_usage_sum
   ▼
llama-grafana (:3000, LAN)
   datasource "prometheus" → http://prometheus:9090 (proxy, uid prometheus)
   дашборды из grafana/dashboards/: основной llama + rag.json (uid rag)
   + gateway.json (uid gateway), папка llama.cpp
```

Ключевое: Prometheus прицеплен к `ai-net` ради job `rag` и job `gateway` — из своих
стеков ему до них не добраться. Это и есть цена интеграции в чужой стек: одна
внешняя сеть + два file_sd-файла + два дашборда.

---

## 7. Поток D: пользователь → LLM (Chatbox и т.п.)

```
Браузер/Chatbox на LAN ──► 192.168.1.215:8088 ──► llm-gateway ──► (ai-net) llama-qwen27b:8080
   Bearer <виртуальный ключ>      строгая auth + лимит токенов   Bearer <llama_api_key>
   OpenAI-совместимый API:
   /v1/chat/completions, /v1/completions, /v1/models, /metrics (только llama-server внутри сети)
```

LLM-модель: Qwen 3.8 27B, MTP-слои, KV q4_0, контекст ~81k (см. ai-compose README).
GPU полностью отдана этой модели; RAG-эмбеддер намеренно на CPU.

---

## 8. Планируемое (Phase 2) — как всё свяжется дальше

```
Phase 2 (не построено):
  rag-core ──(ai-net, DNS "llama")──► llama-qwen27b:8080
    — OpenAI-прокси /v1 в rag-core: агент ходит в ОДНУ точку,
      rag-core сам решает: поиск → inject в контекст → запрос к LLM
    — виртуальная модель "+rag" для Chatbox
    — LAN-биндинг 8090 (сейчас только 127.0.0.1)
  Алиас llama прописан в compose ai-compose (ai-net: aliases) и активен
  в живом контейнере (проверено 2026-11-27: upstream шлюза отвечает).
```

---

## 9. Секреты и где они лежат

| Секрет | Файл | Кто использует | Как передается |
|---|---|---|---|
| `rag_api_key` | `/mnt/GameLinux/RAG/secrets/rag_api_key` | opencode → rag-core; человек в curl | Bearer; в opencode через `{file:...}` (ключ не в конфиге) |
| `qdrant_api_key` | `/mnt/GameLinux/RAG/secrets/qdrant_api_key` | rag-core → qdrant | Bearer; монтируется в контейнер файлом |
| `rerank_api_key` | `/mnt/GameLinux/RAG/secrets/rerank_api_key` | rag-core → rag-reranker; Dify GUI → rag-reranker | Bearer; монтируется файлом; в Dify GUI вводится вручную |
| `weaviate_api_key` | `/mnt/GameLinux/RAG/secrets/weaviate_api_key` | rag-core → dify-weaviate-1 | Bearer; монтируется файлом |
| `llm-gateway virtual keys` | `~/llm-gateway/secrets/keys/default.key` (+ `sha256:<hash>` в `gateway.yaml`) | клиенты LLM → `llm-gateway:8088` | Bearer от клиента; raw-key gitignored, в конфиге только hash |
| `llama_api_key` | `~/ai-compose/secrets/llama_api_key` | **только** `llama-server` (auth), `llm-gateway` (upstream подмена), `llama-prometheus` (скрейп метрик) | Bearer; файл, три маунта read-only |
| `SEARXNG_SECRET` | `~/websearch/.env` | searxng (session) | env |
| `CRAWL4AI_API_TOKEN` | `~/websearch/.env` | агент → crawl4ai | Bearer |
| `GRAFANA_USER/PASSWORD`, `LAN_IP` | `~/ai-compose/.env` | grafana, порты | env |

Все `secrets/` и `.env` — gitignored во всех четырёх репо.

---

## 10. Жизненный цикл и порядок запуска

```
1. ai-compose:  docker compose up -d     (только мониторинг: prometheus, grafana,
                 node-exporter; llama — под profile `llama`, поднимается run.sh)
                 ./run.sh               (llama-qwen27b → GPU, ~минута на загрузку 27B;
                 KV-снимки; ходит в llama через `docker compose exec -T`)
2. llm-gateway: cd ~/llm-gateway && make up && make test
                единственный клиентский вход LLM на :8088
3. RAG:         make init    (one-shot: .env, три ключа, модель реранкера, docker network create ai-net)
                make up      (build rag-core; embedder+qdrant+core; healthcheck'и)
                make ingest  (индексация корпуса)
4. websearch:   docker compose up -d     (самодостаточный)
5. opencode:    mcp.rag в ~/.config/opencode/opencode.json, LLM — llama-local → http://127.0.0.1:8088/v1
```

Зависимости: `llm-gateway` → `ai-net` + `llama:8080` внутри сети + `AI_COMPOSE_DIR/secrets/llama_api_key`; RAG → `ai-net`; ai-compose и websearch друг от друга не зависят.

---

## 11. Быстрая навигация: «а где это?»

| Вопрос | Ответ |
|---|---|
| Где LLM отвечает? | `llama-qwen27b:8080` только внутри `ai-net` (alias `llama`); клиенты — `llm-gateway:8088` (`127.0.0.1` / LAN), Bearer виртуального ключа |
| Где агент ищет в доках? | opencode → MCP → `rag-core:8090/mcp` |
| Где вектора? | `rag-qdrant:6333`, collection `docs`, 1024-dim, 158 точек |
| Где эмбеддинги считаются? | `rag-embedder:8081`, bge-m3 q8_0, CPU, тот же образ llama.cpp |
| Где реранкинг? | `rag-reranker:8091`, bge-reranker-v2-m3, CPU; `127.0.0.1:8091` на хосте |
| Где веб-поиск? | `searxng:8081` + `crawl4ai:11235` (localhost only) |
| Где графики? | Grafana `http://192.168.1.215:3000`, дашборд RAG: `/d/rag` |
| Где сырые метрики? | Prometheus:9090 (не опубликован — через Grafana proxy) |
| Как rag-core видит llama? | ai-net, DNS-имя `llama` (алиас уже в compose; путь rag-core→LLM появится в Phase 2) |
| Как prometheus видит rag-core? | ai-net, `targets/rag.yml` → `rag-core:8090` |
| Что снаружи точно недоступно? | embedder, qdrant (internal-сеть), prometheus, node-exporter, llama-ключ |
| Разбор RAG-сборки | `postmortem-rag-build.md` (в этом репо) |
| Правила для ИИ-агента | `rules.md` (в этом репо): приоритеты, MCP/RAG-поиск, фиксация изменений |

---

## 12. Стек Dify (добавлен 2026-11-20, ADR-013)

GUI-стек для индексации документов (в т.ч. PDF): `/mnt/GameLinux/dify`,
compose Dify 1.20.0 (релиз 2026-11-18). **Отдельный самодостаточный стек**;
RAG-стек не тронут.

| Контейнер | Роль |
|---|---|
| `dify-api-1` (healthy) | backend, :5001 внутри; образ **`dify-api-patched:1.20.0`** (форк с патчем weaviate) |
| `dify-api_websocket-1` | WebSocket-сервер (тот же образ `dify-api-patched:1.20.0`), :5001 внутри |
| `dify-web-1` | console UI |
| `dify-worker-1`, `dify-worker_beat-1` | асинхронная обработка документов (образ `dify-api-patched:1.20.0`) |
| `dify-plugin_daemon-1` | плагины (5003 наружу **не** опубликован) |
| `dify-sandbox-1`, `dify-local_sandbox-1`, `dify-agent_backend-1`, `dify-agent_ssrf_proxy-1` | sandbox/агенты |
| `dify-init_permissions-1` | one-shot: инициализация прав (exited 0 при старте) |
| `dify-db_postgres-1` (healthy) | метаданные (вместо MySQL из RAGFlow) |
| `dify-weaviate-1` | вектор-стор (свой, изолирован от Qdrant) |
| `dify-redis-1` (healthy), `dify-ssrf_proxy-1`, `dify-nginx-1` | кэш, прокси, GUI |

Порты наружу: **только** `192.168.1.215:8888` (LAN, nginx → GUI; не 0.0.0.0,
не localhost — переведено с localhost 2026-11-20). 443 и 5003 сняты.
Сеть `dify_default`: к ней подключены контейнеры RAG-стека —
`rag-embedder` с алиасом **`embedder`**, `rag-reranker` с алиасом **`reranker`**
(`docker network connect --alias <alias> dify_default <container>`) и `rag-core`
(без алиаса, статически в compose RAG; ходит к сервису `weaviate`) —
проверено: POST `embedder:8081/v1/embeddings` → 1024-dim; GET `reranker:8091/health`;
`rag-core` → `weaviate:8080` (2026-11-20).
Дополнительно: `rag-reranker` также подключён к `ai-net` (необходимо для публикации
порта `127.0.0.1:8091` — контейнер только на `internal`-сети не может публиковать порты,
подтверждено 2026-11-20).
После `docker compose down` Dify сеть пересоздаётся — переподключать все три (runbook §3).

Провайдеры (ввести в Dify Console → Model Providers → OpenAI-API-compat):
- **Embedding**: `http://embedder:8081/v1`, модель `bge-m3`, dim 1024, ключ — любая непустая строка.
- **LLM**: `http://192.168.1.215:8088/v1` (через `llm-gateway`), модель `qwen-27b`, ключ — виртуальный `~/llm-gateway/secrets/keys/default.key` (ввести в Dify Console вручную; пока часть потребителей ещё на прямом `:8080`, см. `~/llm-gateway/gateway-tasks.md` §2)
- **Rerank** (2026-11-20): `http://reranker:8091`, модель `bge-reranker-v2-m3`,
  ключ — `RAG/secrets/rerank_api_key` (Bearer). Сервис `rag-reranker` живёт в
  RAG-репо (commit `98ee4d9`): FastAPI + CrossEncoder на CPU, формат
  `query`/`documents`/`top_n` → `results[].relevance_score`.

Тестовый датасет (test_file, лорный тест-документ): 309 сегментов, чанкинг
`@@@CHUNK@@@`, крошка пути, max_tokens 1024, overlap 0. **Semantic search**
(hybrid отключён — BM25 на EN-стоп-словах, корпус смешанный; ADR-013).
**MCP-поиск по датасетам Dify** (2026-11-20, RAG `7f9a32e`): `rag-core` читает
все классы `Vector_index_*` в weaviate через `POST /v1/search/{class}/near-vector`
(форк Dify игнорирует GraphQL-тела и `?vector=` в REST) и объединяет с Qdrant;
финальный топ — реранкером `bge-reranker-v2-m3`. MCP `search(query, k, source)`,
`source=all|qdrant|dify`; имя документа в weaviate не хранится (только
dataset_id/document_id/chunk_index) — определяется по тексту.

Два векторных хранилища осознанно (ADR-013): Qdrant (агент/MCP) и Weaviate
(человек/GUI) — изолированы стеками.
