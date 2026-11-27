# Задачи

> L3. Статусы: `done` / `open` / `deferred` / `dropped`.
> Каждая задача — дата + ссылка (коммит, файл, ADR).

---

## Done (закрыто)

### LLM-шлюз — параллельный запуск (2026-11-27, `selfcortex/llm-gateway` main)
- [x] Репо `~/llm-gateway`: compose (agentgateway v1.7.0 по digest), Makefile (init/render/validate/up/down/logs/test), шаблон конфига, smoke-тесты
- [x] Строгая авторизация (один клиентский ключ, в конфиге только `sha256:<hash>`), подмена ключа на upstream из файла, allowlist модели `qwen-27b`
- [x] Прозрачный прокси: обычный ответ и SSE без буферизации, `usage` в метриках, аудит в SQLite без тел запросов
- [x] Мониторинг в существующем стеке: job `gateway` (`targets/gateway.yml`) + дашборд `gateway.json`; `up{job="gateway"}=1`
- [x] Проверки: 401 без/с неверным ключом, 404 на неизвестную модель, 200, SSE с чанками/usage/`[DONE]`, 429 при исчерпании общего бюджета (отдельный тестовый экземпляр)
- [x] OpenCode переведён на `http://127.0.0.1:8088/v1` + виртуальный ключ (реальный `opencode run`); доступ из контейнера Dify подтверждён
- [x] `ai-compose`: порты `8080` у `llama-server` убраны из compose; `run.sh` переведён на внутренний loopback (`docker compose exec -T`) для `/health` и `/slots`
- [x] Штатный перезапуск `~/ai-compose/run.sh` (2026-11-27): контейнер healthy, KV-снимок через `docker compose exec -T`, `:8080` на хосте не слушается
- [x] Алиас `llama` на `ai-net` подтверждён (2026-11-27): прописан в compose ai-compose, upstream шлюза отвечает через `http://llama:8080`
- [x] Спека добавлена в `infra-docs/gateway.md`; правки `map.md`, `runbook.md`, `principles.md`, `decisions.md`
- Спека и дневник: `~/llm-gateway/README.md`, `~/llm-gateway/PROGRESS.md`, `infra-docs/gateway.md`

### RAG Phase 1 — MCP-поиск (2026-11-19, `selfcortex/RAG` main)
- [x] Стек из 3 контейнеров: rag-core / rag-embedder (bge-m3, CPU) / rag-qdrant — healthy
- [x] Индексация корпуса: 4 файла → 159 чанков → 158 точек, 0 ошибок
- [x] Разгадано 158 vs 159: два идентичных трёхстрочных блока в `AUDIT…md` (строки 139–141, 302–304) → один UUID → upsert-дедуп
- [x] Верификация ID: пересчёт `UUID(sha256(path+'\0'+body))` из сохранённого текста — 158/158 совпали
- [x] Поиск: EN, RU, смешанные — топ-хиты корректны; кросс-лингва RU→EN работает
- [x] MCP handshake: initialize → session id → initialized → tools/list (3 инструмента) → tools/call
- [x] `get_document` по кириллическому имени (`ОТЧЁТ.md`) — полный документ через MCP
- [x] REST `/search` для CLI (Makefile `make search`)
- [x] 14 багов найдено и исправлено — полный список в `postmortem-rag-build.md` §5

### Интеграция в ai-compose (2026-11-19, `selfcortex/rocm-qwen27b-mtp-docker` main)
- [x] Коммит `2e52147` «rag: scrape rag-core + dashboard (external ai-net)»:
  llama-server на ai-net (алиас `llama`), prometheus на ai-net, job `rag`,
  `targets/rag.yml`, `dashboards/rag.json`
- [x] Коммит `bae61eb` «run.sh: mark started=1 before compose up» (чужая правка, отдельно)
- [x] Runtime: `docker network connect --alias llama ai-net llama-qwen27b` (без рестарта LLM)
- [x] Prometheus: `up{job="rag"}=1`, `search_total` растёт (4 → 22 за проверки),
  `sum(ingest_chunks_total)=159`
- [x] Grafana: дашборд uid `rag`, папка llama.cpp, `/d/rag`, подхвачен file-provider'ом без рестарта

### Репозитории (2026-11-19)
- [x] `selfcortex/RAG` — создан, 3 коммита (код, docs-фиксы, gitignore REVIEW.md)
- [x] `selfcortex/rocm-qwen27b-mtp-docker` — запушены коммиты RAG-интеграции
- [x] Модель bge-m3: скачана, sha256 сверен с HF LFS oid (`aa473d51…`)

### Гибридный MCP-поиск: qdrant + датасеты Dify + rerank (2026-11-20, `selfcortex/RAG` `7f9a32e`)
- [x] rag-core на сети `dify_default` (статически в compose); weaviate по сервис-имени `weaviate`
- [x] Weaviate-форк Dify: работает только `POST /v1/search/{class}/near-vector`
  (GraphQL-тела и `?vector=` в REST игнорируются); ответ best-first, без distance
- [x] `search(query, k, source, path)`: кандидаты Qdrant 20 + по 10 с класса `Vector_index_*`,
  реранкер bge-reranker-v2-m3 (≤60), fallback без реранкера при его падении
- [x] Проверка: «год великого перелома» — test_file-чанк 2.7 топ-1 (rerank 0.665 vs 0.46,
  эмбеддер дал разрыв 0.03); «Курукшетра 1026» — топ-1 0.8765; infra-запросы — qdrant как раньше
- [x] `list_collections` теперь отдаёт и классы датасетов Dify
- [x] Сеть Dify пересоздаётся после `down` — переподключать embedder + reranker + rag-core (runbook §3)

### Dify-GUI + rerank в GUI (2026-11-20, 5a/5b/5c закрыты)
- [x] 5a: стек Dify 1.20.0 up/healthy, GUI LAN-only `192.168.1.215:8888`, embedder с алиасом `embedder` (1024-dim)
- [x] 5b: аккаунт в GUI, провайдеры Embedding (`http://embedder:8081/v1`, bge-m3) и LLM (`http://192.168.1.215:8080/v1`, qwen-27b);
      первый (тестовый) датасет test_file — 309 сегментов, `@@@CHUNK@@@`, semantic search (hybrid отключён)
- [x] 5c: сервис `rag-reranker` (commit `98ee4d9`) + провайдер Rerank в GUI (OpenAI-API-compatible,
      `http://reranker:8091`, ключ `RAG/secrets/rerank_api_key`), rerank включён в Retrieval Settings датасета — проверено в GUI

### Документация (2026-11-20)
- [x] `postmortem-rag-build.md` (566 строк: 14 багов, уроки, верификация)
- [x] `map.md` — карта трёх стеков (сети, порты, потоки A–D, секреты)
- [x] `principles.md`, `decisions.md`, `tasks.md`, `runbook.md`, `README.md` — этот репо
- [x] Push репо на GitHub: `selfcortex/infra-spec`, `083314b` (2026-11-20)

---

## Open (открыто)

| # | Задача | Где | Примечание |
|---|---|---|---|
| 2 | Description GitHub-репо `selfcortex/RAG-local` — вставить текст | UI GitHub | Текст в `map.md` §11 / был в postmortem §9; без PAT только через UI |
| 11 | Переключить остальных потребителей LLM на `:8088/v1` + виртуальный ключ: Dify GUI (провайдер LLM), Chatbox, прочие устройства | Dify Console / клиенты | `:8080` уже закрыт (2026-11-27) — провайдер LLM в Dify (`http://192.168.1.215:8080/v1`) сейчас не работает; переключить на `http://192.168.1.215:8088/v1` + виртуальный ключ |
| 13 | После перезапуска: `make test` в `~/llm-gateway`, `up{job="llama"}=1`, недоступность `:8080` с хоста и LAN | llm-gateway / ai-compose | Недоступность `:8080` подтверждена (connection refused); остаётся `make test` + `up{job="llama"}=1` — блокируется: `llama-prometheus` сейчас Exited, поднять и проверить |

---

## Deferred (отложено)

### Phase 2: LLM-интеграция RAG
| # | Задача | Блокер/зависимость |
|---|---|---|
| 5 | OpenAI-прокси `/v1` в rag-core: агент ходит в одну точку, rag-core сам решает search → inject → llama | алиас `llama` (активен), `secrets/llama_api_key` доступный rag-core |
| 6 | Виртуальная модель `+rag` для Chatbox | #5 |
| 7 | LAN-биндинг rag-core:8090 (сейчас только 127.0.0.1) | решение по auth (Bearer уже есть) |
| 8 | Qwen3-Embedding-0.6B (instruction-префикс) — запасной эмбеддер | деградация кросс-лингвы bge-m3 (пока не наблюдается) |

### Наблюдаемость
| # | Задача | Блокер |
|---|---|---|
| 9 | Alertmanager (rules/ в prometheus пуст) | приоритет; job'а уже есть |
| 10 | Мониторинг websearch (SearXNG/Crawl4AI не скрейпятся) | осознанно: не LLM-нагрузка; при росте — те же паттерны file_sd |

---

## Dropped (отброшено)

| # | Что | Почему | Дата |
|---|---|---|---|
| 1 | LLM-прокси + виртуальная модель `+rag` в Phase 1 | MCP-first: агент сам решает; прокси = лишняя точка отказа (ADR-002) | 2026-11 |
| 2 | Chatbox-обёртка над RAG | то же; Chatbox ждёт переключения на `:8088` (задача #11) — прямой `llama:8080` снят 2026-11-27 | 2026-11 |
| 3 | Отдельный Prometheus/Grafana для RAG | дублирование мониторинга запрещено (принцип 1.4) | 2026-11 |
| 4 | Redis для очереди инджеста | корпус = десятки файлов; in-memory достаточно (ADR-008) | 2026-11 |
| 5 | XLM-RoBERTa / mRoPE-путь в llama.cpp | bge-m3 заработал с первого раза, запасной план не понадобился (ADR-001) | 2026-11 |
| 6 | FastMCP (mcp v1) | v2 принят как есть (ADR-005); откат на `mcp<2` не рассматривался | 2026-11 |
| 7 | `0.0.0.0`-биндинг RAG | безопасность: Phase 1 только localhost (принцип 1.7) | 2026-11 |
| 8 | RAGFlow-сценарий A (замена RAG-стека) | ES+MySQL+MinIO+NATS+ClickHouse, ~8–12 GiB RAM, два векторных хранилища в одном стеке = нарушение «без дублей»; заменён Dify-GUI рядом (ADR-013) | 2026-11-20 |
