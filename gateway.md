# LLM Gateway — спецификация (`~/llm-gateway`)

Статус: **развёрнут, `:8080` закрыт** (у `llama-qwen27b` нет опубликованных портов, доступ — только через шлюз `:8088`). Остаётся переключить оставшихся потребителей — задача №1 ниже.

Цель: единственная управляемая точка входа для всех клиентов LLM (`qwen-27b`) — проверка виртуального ключа, лимит токенов, аудит, прозрачное проксирование в `llama-server` без изменения промпта.

---

## 1. Стек

| Компонент | Значение |
|---|---|
| Репозиторий | `~/llm-gateway` (git, remote `selfcortex/llm-gateway`) |
| Образ | `ghcr.io/agentgateway/agentgateway@sha256:60216aaf…` (v1.7.0, pinned by digest) |
| Контейнер | `llm-gateway`, `restart: unless-stopped`, пользователь `GW_UID:GW_GID` |
| Сеть | `ai-net` (external), IP внутри `172.20.0.0/16` |
| Порты на хост | `127.0.0.1:8088` + `${LAN_IP}:8088` → контейнер `:4000` |
| Внутренние порты (не публикуются) | admin `:15000` (127.0.0.1 внутри контейнера), stats `:15020` (0.0.0.0 внутри контейнера), readiness `:15021` |
| Upstream | `http://llama:8080/v1` (алиас `llama` в `ai-compose/docker-compose.yml`) |
| Upstream-ключ | `~/ai-compose/secrets/llama_api_key` — монтируется read-only в `/run/secrets/llama_api_key`, читается из файла (ротация без рестарта) |
| Клиентские ключи | `~/llm-gateway/secrets/keys/default.key` (сырой, gitignored); в конфиге только `keyHash: sha256:…` |
| Аудит | SQLite `~/llm-gateway/gw-data/audit.db` (таблица `request_logs`, тела не хранятся) |
| Метрики | `gateway:15020` → существующий `llama-prometheus` (job `gateway`, `targets/gateway.yml`) |
| Дашборд | Grafana `grafana/dashboards/gateway.json` (uid `gateway`, папка `llama.cpp`) |

---

## 2. Конфигурация (`config/gateway.tmpl.yaml` → `make render` → `config/gateway.yaml`)

```yaml
config:
  adminAddr: 127.0.0.1:15000        # не опубликован на хост
  readinessAddr: 127.0.0.1:15021    # не опубликован
  statsAddr: 0.0.0.0:15020          # scrape только через ai-net
  database:
    url: sqlite:///data/audit.db    # метаданные запросов без тел

gateways:
  default:
    port: 4000

llm:
  policies:
    apiKey:
      mode: strict                  # без ключа — 401
      keys:
        - keyHash: sha256:…         # hash клиентского ключа (ключ — make init, хеш подставляет make render)
          metadata:
            name: default
    cors:
      allowOrigins: ["http://localhost"]
      allowMethods: [GET, POST]
      allowHeaders: [authorization, content-type]
    localRateLimit:
      - type: tokens
        maxTokens: 999000000        # общий бюджет, в памяти (сброс при рестарте) — 2026-11-27: 2M/ч → 999M/60s
        tokensPerFill: 999000000
        fillInterval: 60s
  models:
    - name: qwen-27b                # единственная видимая модель
      passthrough: detect           # тело не меняется (KV/prefix-кеш llama-server цел)
      provider:
        custom:
          formats:
            - type: completions
      params:
        baseUrl: http://llama:8080/v1
        apiKey:
          file: /run/secrets/llama_api_key   # подмена ключа только на upstream
```

Команды: `make init` → `make render` → `make validate` → `make up` → `make test`.

---

## 3. Взаимодействие

```
Клиент (OpenCode, Chatbox, Dify, curl)
   │  Authorization: Bearer <виртуальный ключ>
   ▼
http://127.0.0.1:8088/v1   (локально)
http://192.168.1.215:8088/v1   (LAN)
   │
   ▼
llm-gateway (:4000 внутри контейнера)
   ├─ CORS preflight
   ├─ strict API-ключ (keyHash)  → 401 при неверном/отсутствующем
   ├─ модель qwen-27b              → 404 на неизвестную
   ├─ токен-бюджет (localRateLimit) → 429 при исчерпании
   ├─ замена ключа: virtual → llama_api_key (файл /run/secrets/llama_api_key)
   └─ passthrough: detect — тело и SSE не модифицируются
   │
   ▼ Bearer <llama_api_key>
http://llama:8080/v1   (внутри ai-net, llama-server :8080, портов на хосте нет)
   │
   ▼
SSE чанки → клиенту; usage считается в метриках + строка в SQLite аудит
```

---

## 4. Что уже проверено (2026-11-27)

- `make up` — конфиг валиден, контейнер слушает `:8088`, список моделей содержит только `qwen-27b`.
- `make test` — `401` без ключа / с неверным, `404` на неизвестную модель, `200` на список моделей и обычный ответ, SSE с чанками, `usage` и `[DONE]`.
- Временный экземпляр с малым бюджетом вернул `200` на потоковый запрос и `429` на следующий (общий лимит работает).
- Prometheus: цели `gateway` и `llama` — `up`, счётчики токенов видны (`agentgateway_gen_ai_client_token_usage_sum`) — проверено, пока `llama-prometheus` был запущен (сейчас Exited; поднять и повторить).
- Grafana: дашборд `gateway` загружен (API проверен).
- Аудит: `gw-data/audit.db`, таблица `request_logs` содержит статус, модель, имя ключа, токены, TTFT; таблица с телами запросов пуста.
- OpenCode: провайдер `llama-local` переведён на `http://127.0.0.1:8088/v1` + `{file:…/default.key}`; `opencode run` получил ответ модели.
- Из контейнера Dify: `:8088/v1/models` — `401` без ключа, `200` с ключом (достижимость по сети подтверждена).
- `ai-compose/run.sh` — проверен `/health` и чтение `/slots` через `docker compose exec -T` (внутри контейнера llama).

---

## 5. Что осталось завершить (открытые задачи)

| # | Задача | Статус |
|---|---|---|
| 1 | Переключить оставшихся потребителей на `:8088/v1` + виртуальный ключ: Dify GUI (провайдер LLM), Chatbox, прочие устройства | open |
| 2 | Убедиться, что при следующем запуске `run.sh` KV-снимок сохраняется/восстанавливается через новый путь (`docker compose exec -T`) | open |
| 3 | Фактически закрыть `:8080` | done 2026-11-27: ports убраны из compose, `run.sh` перезапущен, `:8080` на хосте не слушается |
| 4 | Повторить `make test` после перезапуска `run.sh` и проверить `up{job="llama"}=1` | open (блокируется: `llama-prometheus` сейчас Exited — поднять и проверить) |
| 5 | Обновить `map.md` / `runbook.md` после фактического закрытия `:8080` | done 2026-11-27 (аудит и правки по живым стекам) |

Откат: вернуть `ports` в `ai-compose/docker-compose.yml` и прежние endpoint клиентам.

---

## 6. Эксплуатация

| Команда | Назначение |
|---|---|
| `cd ~/llm-gateway && make up` |render конфига + запуск шлюза |
| `make test` |дымовые тесты API (401/404/200/SSE) |
| `make logs` |логи контейнера |
| `make down` |остановка шлюза |
| `cat secrets/keys/default.key` |показать клиентский ключ для настройки потребителей |
| `sqlite3 gw-data/audit.db "SELECT http_status, gen_ai_request_model, total_tokens FROM request_logs ORDER BY started_at DESC LIMIT 10;"` |последние запросы аудита |
