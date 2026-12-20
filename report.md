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

сначала начинаю взаимодействие с мсп

'{"jsonrpc":"2.0","method":"notifications/initialized"}' | curl.exe -i $url @headers --data-binary "@-"

отправляю уведомление о готовности 

'{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' | curl.exe -i $url @headers --data-binary "@-"

получаю список инструментов вижу что там есть только пинг и к нему не надо передавать аргументы

'{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}' | curl.exe -i $url @headers --data-binary "@-"

вызываю пинг и получаю в ответ понг



далее на 6

в тулсах релазована фунцкция lookup_club_room

далее в server добавлен импорт функции lookup_club_room

и вызов ее

далее потестил

'{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' | curl.exe -i $url @headers --data-binary "@-"

посмотрели список инструментов и там есть новая фнукция 

'{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' | curl.exe -i $url @headers --data-binary "@-"

вызвали ее он клуба орбит и получили ее описание 

'{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"67"}}}' | curl.exe -i $url @headers --data-binary "@-"

а тут не получили 

'{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' | curl.exe -i $url @headers --data-binary "@-"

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


на 10

открыли в вскоде добавили там нашего мсп но ток назвали его mcpipr5 но только в русской раскладке далее в чате попросили у агента инфу про клуб орбит и он нашел 
