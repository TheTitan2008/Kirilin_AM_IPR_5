отче кирилина александра михайловича по ипр дз5

группа бпми269

сделано на 10 баллов(но в последнем пункте мсп развернут на пк а не на вм)

на 4

сначала запускаем сервер 

.\.venv\Scripts\python.exe server.py --host 127.0.0.1 --port 8000

далее в другом терминале  снаачла заранее задаем адрес и заголовки 

$url = "http://127.0.0.1:8000/mcp"
$headers = @("-H", "Content-Type: application/json", "-H", "Accept: application/json, text/event-stream")

далее я буду всегда их подставлять чтобы не писать по несколько раз одно и тоже 

'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"student","version":"1"}}}' | curl.exe -i $url @headers --data-binary "@-"

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 10:10:25 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

сначала начинаю взаимодействие с мсп

$headers += @("-H", "MCP-Protocol-Version: 2025-11-25")

'{"jsonrpc":"2.0","method":"notifications/initialized"}' | curl.exe -i $url @headers --data-binary "@-"

HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 10:11:00 GMT
server: uvicorn
content-type: application/json
content-length: 0

отправляю уведомление о готовности 

'{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' | curl.exe -i $url @headers --data-binary "@-"

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 10:11:15 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}

получаю список инструментов вижу что там есть только пинг и к нему не надо передавать аргументы

'{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}' | curl.exe -i $url @headers --data-binary "@-"

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 10:11:29 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}

вызываю пинг и получаю в ответ понг



далее на 6

в тулсах релазована фунцкция lookup_club_room

далее в server добавлен импорт функции lookup_club_room

и вызов ее

далее потестил

.\.venv\Scripts\python.exe -m unittest discover -s tests -v

test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

Ran 4 tests in 0.002s

OK

'{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' | curl.exe -i $url @headers --data-binary "@-"

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 10:49:25 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

посмотрели список инструментов и там есть новая фнукция 

'{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' | curl.exe -i $url @headers --data-binary "@-"

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 10:52:24 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}

вызвали ее он клуба орбит и получили ее описание 

'{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"67"}}}' | curl.exe -i $url @headers --data-binary "@-"

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 10:55:53 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}

а тут не получили 

'{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' | curl.exe -i

и тут не получили ww

8 - запустили мсп в докрере на моем пк 

FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY server.py tools.py schedule.json ./
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]

поменяли докрефайл

cd /d D:\ICPC_dep\hw5_mcp\starter
docker build -t club-server .

собрали

там дальше запустилии сделали вс етеже запросы что и в прошлом пункте про баллы 6 

docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-server

2c23e5dae5f1502c4145e52a0f7e1b98971a2a73bdc3e158290a0094bd1dfc01

$url = "http://127.0.0.1:8000/mcp"
$headers = @("-H", "Content-Type: application/json", "-H", "Accept: application/json, text/event-stream")

'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"student","version":"1"}}}' | curl.exe -i $url @headers --data-binary "@-"

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 11:45:15 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

$headers += @("-H", "MCP-Protocol-Version: 2025-11-25")

'{"jsonrpc":"2.0","method":"notifications/initialized"}' | curl.exe -i $url @headers --data-binary "@-"

HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 11:45:31 GMT
server: uvicorn
content-type: application/json
content-length: 0

'{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' | curl.exe -i $url @headers --data-binary "@-"

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 11:45:40 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

'{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' | curl.exe -i $url @headers --data-binary "@-"

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 11:45:48 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}

на 10

открыли в вскоде добавили там нашего мсп но ток назвали его mcpipr5 но только в русской раскладке далее в чате попросили у агента инфу про клуб орбит и он нашел
