# Отчет по ДЗ 5

Я нарешал на **8**

## 4. Готовый инструмент на localhost

- `initialize`:

  ```bash
  curl -i -X POST [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-client","version":"1.0"}}}'
  ```

  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 17:56:13 GMT
  server: uvicorn
  content-type: application/json
  content-length: 275

  {"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
  ```

- `notifications/initialized`:

  ```bash
  curl -i -X POST [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
  ```

  ```http
  HTTP/1.1 202 Accepted
  date: Sun, 20 Dec 2026 18:03:31 GMT
  server: uvicorn
  content-type: application/json
  content-length: 0
  ```

- `tools/list`:

  ```bash
  curl -i -X POST [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
  ```

  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 18:05:08 GMT
  server: uvicorn
  content-type: application/json
  content-length: 334

  {"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
  ```

- `tools/call`:

  ```bash
  curl -i -X POST [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
  ```

  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 18:05:44 GMT
  server: uvicorn
  content-type: application/json
  content-length: 131

  {"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
  ```

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы: у `ping` в `inputSchema` стоит `"type": "object"`, поле `properties` пустое (`{}`), а списка обязательных аргументов `required` нет — значит аргументы не нужны, поэтому в `tools/call` передал `"arguments": {}`.

## 6. Поиск аудитории на localhost

### Запуск тестов

```text
<ВСТАВЬ СЮДА ВЫВОД: .venv/bin/python -m unittest discover -s tests -v>
```

### Локальный `tools/list`

```bash
curl -i [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:28:03 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

### Вызов `lookup_club_room` для `orbit`

```bash
curl -i [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:33:00 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

### Вызов `lookup_club_room` для `ORBIT`

```bash
curl -i [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:33:32 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:

  ```bash
  docker build -t clubs .
  docker run -d --name clubs -p 127.0.0.1:8000:8000 clubs
  ```

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

  ```text
  ubuntu@hw4-l6-vm:~/starter$ docker ps
  CONTAINER ID   IMAGE     COMMAND                  CREATED         STATUS         PORTS                      NAMES
  60b09e94f910   clubs     "python server.py --…"   6 seconds ago   Up 5 seconds   127.0.0.1:8000->8000/tcp   clubs

  ubuntu@hw4-l6-vm:~/starter$ curl -i [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"vm","version":"0.1"}}}'
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 20:15:12 GMT
  server: uvicorn
  content-type: application/json
  content-length: 275

  {"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

  ubuntu@hw4-l6-vm:~/starter$ curl -i [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
  HTTP/1.1 202 Accepted
  date: Sun, 20 Dec 2026 20:15:46 GMT
  server: uvicorn
  content-type: application/json
  content-length: 0

  ubuntu@hw4-l6-vm:~/starter$ curl -i [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 20:16:21 GMT
  server: uvicorn
  content-type: application/json
  content-length: 767

  {"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

  ubuntu@hw4-l6-vm:~/starter$ curl -i [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 20:16:56 GMT
  server: uvicorn
  content-type: application/json
  content-length: 135

  {"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
  ```

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
