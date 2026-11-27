# Runbook — эксплуатация

> L3. Операции: запуск, ротация, реинджест, «что делать если X».
> Команды проверяются на том, что реально лежит в стеках.

---

## 1. Запуск с нуля (порядок важен)

```bash
# 1. LLM + мониторинг (самодостаточный)
cd ~/ai-compose
make init            # .env из example + secrets/llama_api_key
docker compose up -d # только мониторинг: prometheus, grafana, node-exporter
#    (llama-server под profile `llama` — plain compose его НЕ поднимает)
./run.sh             # llama-qwen27b (GPU, ~минута) + KV-снимки + изоляция
#    десктопа; ходит в llama через `docker compose exec -T`,
#    поэтому порт :8080 на хосте не нужен

# 2. LLM-шлюз (требует ai-net и запущенный llama)
cd ~/llm-gateway
make up              # render конфига + валидация + запуск шлюза на :8088
make test            # дымовые тесты API (401/404/200/SSE)

# 3. RAG (требует ai-net)
cd /mnt/GameLinux/RAG
make init            # .env, secrets/{rag_api_key,qdrant_api_key}, docker network create ai-net
make up              # build rag-core; embedder+qdrant; ждёт healthy
make ingest          # индексация корпуса (idempotent, patch-режим)

# 4. websearch (самодостаточный, независим)
cd ~/websearch
docker compose up -d

# 5. Агент
#    mcp.rag в ~/.config/opencode/opencode.json, LLM — llama-local → http://127.0.0.1:8088/v1
```

Зависимости: `llm-gateway` → `ai-net` + `llama:8080` внутри сети + `AI_COMPOSE_DIR/secrets/llama_api_key`; RAG → `ai-net` (создаётся в `make init` RAG; ai-compose и llm-gateway объявляют её `external` и не создают сами). ai-compose и websearch друг от друга не зависят.

### Остановка (порядок обратный)

```bash
# 1. шлюз — сначала, чтобы клиенты сразу видели отказ, а не висели на прокси
cd ~/llm-gateway && make down
# 2. llama — Ctrl+C в `./run.sh` (KV-снимок сохраняется при выходе)
#    либо жёстко: cd ~/ai-compose && docker compose --profile llama stop llama-server
# 3. остальное — RAG, websearch, Dify, мониторинг (мониторинг последним,
#    пока живёт что-то для наблюдения)
cd /mnt/GameLinux/RAG && docker compose down
cd ~/websearch && docker compose down
cd /mnt/GameLinux/dify && docker compose down
cd ~/ai-compose && docker compose down
```

## 2. Проверка здоровья

```bash
docker compose ps                 # в каждом стеке (ai-compose, llm-gateway, RAG, Dify, websearch): все (healthy)
curl -s http://127.0.0.1:8090/health          # rag-core: {"status":"ok",...}
curl -s http://192.168.1.215:3000/api/health  # grafana
cd ~/llm-gateway && make test                  # шлюз: 401/404/200/SSE
# Prometheus: job'ы up (через Grafana proxy или docker exec)
docker exec llama-prometheus wget -qO- http://localhost:9090/api/v1/query?query=up
systemctl is-active rag-sync.timer    # автообновление спеки в qdrant
```

## 3. Повседневные операции

### Поиск (человек, без MCP)
```bash
cd /mnt/GameLinux/RAG
make search Q="как работает KV cache"     # REST /search, Bearer из secrets
```

### Переиндексация
```bash
cd /mnt/GameLinux/RAG
make ingest                # patch-режим: только изменённые файлы (state.json)
# полный рескан всего корпуса:
curl -s -X POST http://127.0.0.1:8090/ingest \
  -H "Authorization: Bearer $(cat secrets/rag_api_key)" -H 'Content-Type: application/json' -d '{}'
```

### Автообновление спеки в qdrant (systemd-таймер)
Спека в Qdrant обновляется сама: системный таймер раз в 10 минут гоняет
`make ingest` (patch-режим). Изменённые файлы пере-эмбедятся (старые чанки
файла удаляются перед upsert), а точки для удалённых/переименованных файлов
чистятся на каждом полном рескане (метрика `ingest_stale_files_total`).
Юниты лежат в репо RAG: `systemd/rag-sync.{service,timer}`.

Установка (один раз, нужен sudo):
```bash
sudo cp /mnt/GameLinux/RAG/systemd/rag-sync.{service,timer} /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now rag-sync.timer
systemctl list-timers rag-sync.timer    # проверка: NEXT должен быть в ~10 мин
```
Срочное обновление без ожидания таймера: `sudo systemctl start rag-sync.service`
(или `make ingest` руками). Смена периода — `OnUnitActiveSec` в timer.

### После инджеста — ОБЯЗАТЕЛЬНО count check
```bash
docker compose run --rm --entrypoint python3 rag-core -c "
from store import Store
s = Store()
pts, _ = s.client.scroll('docs', limit=500, with_payload=True, with_vectors=False)
from collections import Counter
print('points:', len(pts), 'paths:', dict(Counter(p.payload['path'] for p in pts)))
"
```
Сверить: точки = чанки − дедупы; пути = все ожидаемые файлы (принцип 2.2).

### Веб-поиск (агентный пайплайн)
```bash
curl "http://localhost:8081/search?q=<query>&format=json"       # SearXNG → URL
curl -X POST http://localhost:11235/crawl \
  -H "Authorization: Bearer $CRAWL4AI_API_TOKEN" -H 'Content-Type: application/json' \
  -d '{"urls":["https://..."]}'                                 # Crawl4AI → markdown
```

### Dify (GUI-стек, ADR-013)
```bash
cd /mnt/GameLinux/dify
docker compose up -d --wait     # 16 контейнеров (15 постоянных + 1 init exited 0); GUI LAN-only: http://192.168.1.215:8888
```
После **любого** `docker compose down` Dify сеть `dify_default` пересоздаётся,
и RAG-контейнеры должны быть подключены заново (алиасы — часть контракта):
```bash
docker network connect --alias embedder dify_default rag-embedder   # embeddings bge-m3
docker network connect --alias reranker dify_default rag-reranker   # POST /rerank (Dify provider)
docker network connect dify_default rag-core                        # MCP-поиск по датасетам Dify (weaviate)
# проверка изнутри:
docker exec dify-api-1 python3 -c "import urllib.request;print(urllib.request.urlopen('http://reranker:8091/health',timeout=10).read().decode())"
```
(алиас embedder/reranker — часть контракта провайдеров Dify; rag-core ходит
к `weaviate` по имени сервиса Dify, без алиаса)
Rerank-провайдер в GUI Dify: OpenAI-API-compatible, тип модели Rerank,
endpoint `http://reranker:8091`, API key = `RAG/secrets/rerank_api_key`
(формат: `query`/`documents`/`top_n` → `results[].relevance_score`,
Dify сам нормализует scores в 0..1).


## 4. Ротация ключей

| Ключ | Где | Как |
|---|---|---|
| `rag_api_key` | `secrets/rag_api_key` | перезаписать файл; rag-core читает при старте → `docker compose restart rag-core`; opencode подхватит при следующем старте (ключ из `{file:...}`) |
| `qdrant_api_key` | `secrets/qdrant_api_key` | перезаписать + `docker compose restart rag-core rag-qdrant` (qdrant читает из env при старте) |
| `rerank_api_key` | `RAG/secrets/rerank_api_key` | перезаписать + `docker compose restart rag-reranker`; **и** обновить API key в Dify GUI (провайдер Rerank) |
| `weaviate_api_key` | `RAG/secrets/weaviate_api_key` | перезаписать + `docker compose restart rag-core` (читается при старте); ключ совпадает с `WEAVIATE_API_KEY` в Dify .env |
| `llama_api_key` | `~/ai-compose/secrets/llama_api_key` | перезаписать; **клиентам не выдаётся** — его знают только `llama-server` (auth), `llm-gateway` (upstream-подмена, файл `/run/secrets/llama_api_key` — читается при изменении, рестарт не нужен) и `llama-prometheus` (`credentials_file`, перечитывается на каждый скрейп) |
| virtual key клиента LLM | `~/llm-gateway/secrets/keys/default.key` | перезаписать файл → `cd ~/llm-gateway && make up` (render пересчитает `sha256:<hash>`) → раздать новый ключ клиентам; старый даёт `401` |

## 5. Что делать если X

| Симптом | Диагностика | Действие |
|---|---|---|
| `up{job="rag"}=0` | `docker network inspect ai-net` — rag-core там? | `docker network connect ai-net rag-core` (или `docker compose up -d rag-core`) |
| Target rag в Prometheus, но ошибки auth | job `rag` не должен иметь credentials | проверить `prometheus.yml`: job rag без `authorization` |
| MCP: `Session not found` | сессия истекла/не создана | повторить handshake: initialize → забрать `mcp-session-id` из заголовка → initialized → call |
| MCP: `Task group is not initialized` | lifespan хоста не вошёл в `session_manager.run()` | проверить main.py (ADR-005); это баг, не эксплуатация |
| Инджест: embedder 500 «input too large» | чанк > physical batch | поднять `-b` (сейчас 2048) или `CHUNK_CHARS`; не `-ub` |
| Инджест: точки не появились | `docker compose logs rag-core` | чаще всего: qdrant 401 (ключ), embedder down (healthcheck) |
| Dify: embedding/rerank «connection refused» | `docker network inspect dify_default` — rag-embedder/rag-reranker там? | переподключить (раздел 3, Dify) — `down` Dify пересоздаёт сеть |
| Dify: rerank 401 | `docker exec dify-api-1` curl `http://reranker:8091/health` с Bearer из `RAG/secrets/rerank_api_key` | ключ в GUI ≠ файлу → обновить в провайдере |
| Reranker: порт 8091 не слушается на хосте | `docker port rag-reranker` пуст, но контейнер healthy | контейнер только на internal-сети не публикует порты; `ai-net` уже в compose — проверить `docker compose config` |
| Точек меньше ожидаемого | count check (§3) | коллизия путей (ADR-007)? Дедуп идентичных тел (норма)? |
| Volume `in use` при удалении | `docker volume ls` + `docker ps` | не бороться: state-схема расширяется монотонно (postmortem баг №14); просто реинджест |
| Qdrant healthcheck падает | `docker exec rag-qdrant ls /bin` | healthcheck на `perl -MIO::Socket::INET` (в образе нет curl/wget; без `$` в compose-строке) |
| Grafana не видит новый дашборд | `curl http://192.168.1.215:3000/api/search?query=rag` | file-provider смотрит в `grafana/dashboards/`; файл валидный JSON? uid уникален? |
| llama не отвечает, RAG работает | раздельные проблемы: RAG не зависит от llama (Phase 1) | `docker compose -f ~/ai-compose/docker-compose.yml ps` |
| Шлюз: `401` у клиента | ключ не совпадает с `sha256:<hash>` в конфиге | `cd ~/llm-gateway && make up` после правки `secrets/keys/default.key`; проверить `cat config/gateway.yaml` |
| Шлюз: `502/503` | llama не поднят или не в `ai-net` | `docker network inspect ai-net` (должны быть `llama-qwen27b` и `llm-gateway`); `docker compose -f ~/ai-compose/docker-compose.yml ps` — модель грузится ~минуту |
| Шлюз: `429` | исчерпан общий токен-бюджет (`localRateLimit`, в памяти) | подождать окно (60 c) или поднять `maxTokens` в `config/gateway.tmpl.yaml` → `make up`; рестарт шлюза обнуляет счётчик |
| Шлюз: `404` на модель | модель не в `llm.models` | в конфиге объявлена только `qwen-27b` |
| Шлюз не стартует | `cd ~/llm-gateway && make validate` | ошибка `--validate-only`: чаще всего опечатка в YAML-шаблоне; `make render` пересобирает `config/gateway.yaml` |
| `up{job="gateway"}=0` | шлюз не в `ai-net` или stats-порт не слышен | `docker network inspect ai-net`; в `ai-compose/prometheus/targets/gateway.yml` должен быть `gateway:15020`; `docker exec llama-prometheus wget -qO- http://gateway:15020/metrics` |
| Порт `8080` всё ещё отвечает | контейнер llama не пересоздан после снятия `ports` | `docker compose -f ~/ai-compose/docker-compose.yml up -d --force-recreate llama-server` (или штатный перезапуск `run.sh`) |
| `run.sh` не может сохранить KV-снимок | новая версия скрипта ходит в llama через `docker compose exec -T` | проверить `docker compose -f ~/ai-compose/docker-compose.yml --profile llama exec -T llama-server curl -s http://127.0.0.1:8080/health` |
| aria2 «OK», файл битый | размер + sha256 | скачать заново; сверять с LFS oid через HF API (принцип 2.3) |
| `pkill` убил shell (exit 143) | паттерн совпал с cmdline shell'а | не pkill по таким паттернам; `docker stop`/`kill` по PID |

## 6. Резервные копии

| Что | Где | Как восстановить |
|---|---|---|
| Qdrant-данные | volume rag (qdrant) | `docker run` qdrant с тем же volume; или просто `make ingest` (полный рескан идемпотентен) |
| State (mtime/hash) | volume `rag_state` | потерять безопасно — полный рескан |
| Модели | `/mnt/AI/` (27B gguf), `/mnt/AI/models/` (bge-m3, bge-reranker), `/mnt/GameLinux/models/` (mmproj, lora) | скачать заново (sha256 известен) |
| Секреты | `secrets/` в трёх репо (ai-compose, llm-gateway, RAG) | `make init` перегенерирует (MCP-ключ потребует перезапуска rag-core) |
| Мониторинг | volume `prom-data` (retention 2d) | не критично — история 2 дня |

**Главное**: RAG полностью воспроизводим — `make init && make up && make ingest`
даёт тот же результат (детерминированные point id, ADR-006).

## 7. Обновление документации

Любое изменение инфраструктуры (compose, порты, сети, сервисы, ключи):
1. правка compose в соответствующем репо → коммит;
2. правка `map.md` (факты) и, если изменилось *почему* — `decisions.md` (новый ADR
   или `superseded`);
3. статусы в `tasks.md`;
4. коммит в `infra-spec`.

Документ без привязки к коммиту = устаревший (правило README).

## 8. LLM-шлюз

После запуска llama в `~/ai-compose`: `cd ~/llm-gateway && make up && make test`.
Клиентский адрес — `http://127.0.0.1:8088/v1` с хоста или
`http://192.168.1.215:8088/v1` из LAN. Модель `qwen-27b`, ключ —
`~/llm-gateway/secrets/keys/default.key`.

При ошибках: `make logs`; проверить job `gateway` и `llama` в Prometheus.
Общий токен-бюджет сбрасывается при перезапуске шлюза. Аудит —
`~/llm-gateway/gw-data/audit.db`.

Миграция завершена (2026-11-27): `ports` у llama-server сняты, `run.sh` ходит
в llama изнутри контейнера (`docker compose exec -T`), `:8080` на хосте не
слушается. Осталось переключить оставшихся потребителей на `:8088` — задача #11
в `tasks.md`. Этапы миграции — в `~/llm-gateway/gateway-tasks.md`.
