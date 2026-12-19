# Отчет по ДЗ 5

Я нарешал на **8**

## 4. Готовый инструмент на localhost
- `initialize`:  

⚡➜ ~ curl -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -d @init.json   
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 12:35:11 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}%   
⚡➜ ~ cat init.json  
{  
    "jsonrpc": "2.0",  
    "id": 1,  
    "method": "initialize",  
    "params": {  
      "protocolVersion": "2025-11-25",  
      "capabilities": {},  
      "clientInfo": {"name": "curl-client", "version": "1.0"}  
    }  
}  

- `notifications/initialized`: моя команда и HTTP-статуc:  
⚡➜ ~ cat notif_init.json  
{  
    "jsonrpc": "2.0",  
    "method": "notifications/initialized"  
}  
⚡➜ ~ curl -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -d @notif_init.json  
HTTP/1.1 202 Accepted  
date: Fri, 18 Dec 2026 11:20:38 GMT  
server: uvicorn  
content-type: application/json  
content-length: 0  

- `tools/list`: моя команда и ответ  
⚡➜ ~ curl -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -d @tools_list.json  
HTTP/1.1 200 OK  
date: Fri, 18 Dec 2026 11:31:53 GMT  
server: uvicorn  
content-type: application/json  
content-length: 334  

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}%  

⚡➜ ~ cat tools_list.json  
{  
    "jsonrpc": "2.0",  
    "id": 2,  
    "method": "tools/list",  
    "params": {}  
}  

- `tools/call`: моя команда и ответ  
⚡➜ ~ curl -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -d @ping.json  
HTTP/1.1 200 OK  
date: Fri, 18 Dec 2026 11:29:37 GMT  
server: uvicorn  
content-type: application/json  
content-length: 131  

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}%  

⚡➜ ~ cat ping.json  
{  
    "jsonrpc": "2.0",  
    "id": 4,  
    "method": "tools/call",  
    "params": {  
        "name":"ping"  
    }  
}  

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:  
в поле properties пустой объект {} и отсутствует поле required, значит инструмент ping не требует никаких аргументов, поэтому в tools/call достаточно передать только "name": "ping"

## 6. Поиск аудитории на localhost

- Вывод тестов:  
⚡➜ starter (US main) python3 -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK

- Список инструментов после регистрации поиска:  
⚡➜ ~ curl -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -d @tools_list.json
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 12:26:30 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}%  
- Мои вызовы для `orbit` и `ORBIT` и оба результата:  
⚡➜ ~ curl -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -d @club_id.json
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 12:24:41 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}%       ⚡➜ ~ cat club_id.json                                                                              
{
    "jsonrpc": "2.0",  
    "id": 5,  
    "method": "tools/call",  
    "params": {  
        "name":"lookup_club_room",
        "arguments":{
            "club_id":"orbit"
        }
    }
}  
⚡➜ ~ curl -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -d @club_id.json   
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 12:30:08 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}%
⚡➜ ~ cat club_id.json
{
    "jsonrpc": "2.0",  
    "id": 5,  
    "method": "tools/call",  
    "params": {  
        "name":"lookup_club_room",
        "arguments":{
            "club_id":"ORBIT"
        }
    }
}
  

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
docker build -t my-server .   
docker run -p 8000:8000 my-server  
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:
(.venv) ⚡➜ starter (US main) docker ps          
CONTAINER ID   IMAGE       COMMAND              CREATED          STATUS          PORTS                                         NAMES
f8ede67d2669   my-server   "python server.py"   37 seconds ago   Up 37 seconds   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp   interesting_chatelet

⚡➜ IPR_hw_5 (US! main) curl -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -d @tools_list.json
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 13:18:00 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}%

⚡➜ IPR_hw_5 (US! main) curl -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -d @club_id.json   
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 13:18:43 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}%     
## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
