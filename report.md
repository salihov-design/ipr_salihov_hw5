# Отчёт по ДЗ 5

Николай Салихов

Выполнен уровень на **6 баллов**.

## 4. Готовый инструмент на localhost

Сервер запущен локально на `127.0.0.1:8000`. Запросы отправлены из второго терминала на `/mcp`.

### 1. `initialize`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"my-client","version":"1.0"}}}'
```

Ответ сервера:

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:57:20 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

Сервер согласовал версию протокола `2025-11-25`.

### 2. `notifications/initialized`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

Ответ сервера:

```http
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 19:58:20 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

Это уведомление без `id`. Сервер вернул `202 Accepted` с пустым телом.

### 3. `tools/list`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

Ответ сервера:

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:58:58 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

В списке инструментов есть `ping`.

### 4. `tools/call`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

Ответ сервера:

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:59:46 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

Вызов `ping` вернул `pong`, `isError` равен `false`.

### Как выбраны аргументы для `ping`

В ответе `tools/list` для `ping` указано, что `inputSchema` описывает объект с пустым `properties` и без обязательных полей. Поэтому в `tools/call` передан пустой объект `"arguments": {}`.

## 6. Поиск аудитории на localhost

В `starter/tools.py` функция `lookup_club_room` ищет в `SCHEDULE` точное совпадение `club_id`. При совпадении она возвращает `room`, иначе возвращает «Клуб не найден». В `starter/server.py` функция импортирована и зарегистрирована через `mcp.tool()(lookup_club_room)`.

### Результат тестов

```bash
.venv/bin/python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

### Проверка через MCP после перезапуска

Повторены `initialize` и `notifications/initialized`, затем запрошен список инструментов и сделаны два вызова поиска. Ниже тело каждого запроса и соответствующая часть реального ответа.

#### Список инструментов (сокращённый ответ)

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

HTTP `200 OK`, тело ответа (лишние поля скрыты):

```json
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"name":"ping"},{"name":"lookup_club_room","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"}}]}}
```

#### Вызов с `orbit`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

HTTP `200 OK`, тело ответа:

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

#### Вызов с `ORBIT`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

HTTP `200 OK`, тело ответа:

```json
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

`orbit` возвращает `Б-204`, а `ORBIT` возвращает «Клуб не найден». В обоих ответах `isError: false`: отсутствие клуба считается обычным результатом, а не ошибкой инструмента.
