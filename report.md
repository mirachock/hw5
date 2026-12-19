# Отчет по ДЗ 5

Я нарешал на **10**

## 4. Готовый инструмент на localhost

- `initialize`: моя команда и ответ
```bash
curl --include  http://127.0.0.1:8000/mcp\
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {},
    "clientInfo": {
      "name": "ExampleClient",
      "version": "1.0.0"
    }
  }
}'
```
```http
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 12:54:46 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```
- `notifications/initialized`: моя команда и HTTP-статус
```bash
curl --include  http://127.0.0.1:8000/mcp\
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25"\
  --data '{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}'
```
```http
HTTP/1.1 202 Accepted
date: Sat, 19 Dec 2026 12:55:02 GMT
server: uvicorn
content-type: application/json
content-length: 0
```
- `tools/list`: моя команда и ответ
```bash
curl --include  http://127.0.0.1:8000/mcp\
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25"\
  --data '{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list",
  "params": {}
}'
```
```http
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 12:55:21 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```
- `tools/call`: моя команда и ответ
```bash
curl --include  http://127.0.0.1:8000/mcp\
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25"\
  --data '{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "ping",
    "arguments": {}
  }
}'
```
```http
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 12:55:51 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

Вот собственно говоря `inputSchema`
```json
"inputSchema":{"properties":{},"type":"object","title":"pingArguments"}
```
Как видно, оно (`properties`) аргументов не требует

## 6. Поиск аудитории на localhost

- Вывод тестов:
```bash
.venv/bin/python -m unittest discover -s tests -v
```
```
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```
- Список инструментов после регистрации поиска:

Были заново проведены `initialize`, `notifications/initialized`, `tools/list`, и полученный результат на последнее (в нем есть и `ping` и `lookup_club_room`)
```json
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```
- Мои вызовы для `orbit` и `ORBIT` и оба результата:
```bash
curl --include  http://127.0.0.1:8000/mcp\
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25"\
  --data '{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "orbit"
    }
  }
}'
```
```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```
Для `orbit` выведен `Б-204`
```bash
curl --include  http://127.0.0.1:8000/mcp\
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25"\
  --data '{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "ORBIT"
    }
  }
}'
```
```json
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```
Для `ORBIT` выведен `Клуб не найден`

(Для послених двух пунктов как выводы приведены `json`, чтобы смотрелось лучше (так как полные `http` были приведены в работе на 4 балла))

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:

Заход на ВМ
```bash
karim@karim-81y4:~$ ssh karim@89.169.148.98
karim@compute-vm-2-2-10-hdd-1797687683858:~$ mkdir starter
karim@compute-vm-2-2-10-hdd-1797687683858:~$ cd starter/
karim@compute-vm-2-2-10-hdd-1797687683858:~$ sudo apt install docker.io 
```

Копирование файлов с ноута на ВМ
```bash
karim@karim-81y4:~/Desktop/mcp_server/starter$ scp -r requirements.txt tools.py server.py schedule.json Dockerfile .dockerignore karim@89.169.148.98:~/starter/
```

Создание образа и контейнера докера
```bash
karim@compute-vm-2-2-10-hdd-1797687683858:~/starter$ sudo docker build -t mcp-server .
karim@compute-vm-2-2-10-hdd-1797687683858:~$ sudo docker run -d -p 127.0.0.1:8000:8000 mcp-server
```

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

```bash
karim@compute-vm-2-2-10-hdd-1797687683858:~$ sudo docker ps
CONTAINER ID   IMAGE        COMMAND                  CREATED              STATUS              PORTS                      NAMES
0d0c16d1ca91   mcp-server   "python server.py --…"   About a minute ago   Up About a minute   127.0.0.1:8000->8000/tcp   dreamy_wing
```

Проверка сервера - то же что и было выше (ничего не поменяется от того где это запускать)
```
karim@compute-vm-2-2-10-hdd-1797687683858:~$ curl --include  http://127.0.0.1:8000/mcp\
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {},
    "clientInfo": {
      "name": "ExampleClient",
      "version": "1.0.0"
    }
  }
}'

HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 14:04:17 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

karim@compute-vm-2-2-10-hdd-1797687683858:~$ curl --include  http://127.0.0.1:8000/mcp\
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25"\
  --data '{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}'

HTTP/1.1 202 Accepted
date: Sat, 19 Dec 2026 14:04:25 GMT
server: uvicorn
content-type: application/json
content-length: 0

karim@compute-vm-2-2-10-hdd-1797687683858:~$ curl --include  http://127.0.0.1:8000/mcp\
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25"\
  --data '{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list",
  "params": {}
}'

HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 14:04:32 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

karim@compute-vm-2-2-10-hdd-1797687683858:~$ curl --include  http://127.0.0.1:8000/mcp\
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25"\
  --data '{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "ping",
    "arguments": {}
  }
}'

HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 14:04:40 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}

karim@compute-vm-2-2-10-hdd-1797687683858:~$ curl --include  http://127.0.0.1:8000/mcp\
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25"\
  --data '{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "ORBIT"
    }
  }
}'

HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 14:04:57 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}

karim@compute-vm-2-2-10-hdd-1797687683858:~$ curl --include  http://127.0.0.1:8000/mcp\
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25"\
  --data '{
  "jsonrpc": "2.0",
  "id": 5,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "orbit"
    }
  }
}'

HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 14:05:08 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```
## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):

Copilot в Vs Code (как в инстукции - https://code.visualstudio.com/docs/agent-customization/mcp-servers)

`mcp-config.json`:
```json
{
  "mcpServers": {
    "my-mcp-server-d9f9a5d4": {
      "tools": [
        "*"
      ],
      "type": "http",
      "url": "http://127.0.0.1:18000/mcp"
    }
  }
}
```

Создание ssh-туннеля:
```bash
karim@karim-81y4:~/Desktop/mcp_server/starter$ ssh -N -L 127.0.0.1:18000:127.0.0.1:8000 karim@89.169.148.98
```

- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:

![alt text](<Снимок экрана_20261219_173959.png>) 

![alt text](image.png)

На фото выше я "раскрыл" его сообщения, откуда хорошо видно что он пользовался mcp