# Отчет по лабораторной работе 1. Работа с сокетами

Студент: Грицкевич Константин Олегович, группа K3341.

Цель работы: изучить основы сетевого взаимодействия на сокетах Python (UDP, TCP, HTTP) и работу с потоками (`threading`).

---

## Задание 1. Обмен сообщениями по UDP

Реализованы UDP-сервер (`task1/udp_server.py`, порт 9001) и UDP-клиент (`task1/udp_client.py`) на сокете `socket.SOCK_DGRAM`. Клиент отправляет `Hello, server`, сервер отвечает `Hello, client`.

```python
# task1/udp_server.py (основной цикл)
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((host, port))
while True:
    data, addr = sock.recvfrom(1024)
    if data.decode("utf-8") == "Hello, server":
        sock.sendto(b"Hello, client", addr)
```

---

## Задание 2. Математические вычисления по TCP

Реализованы TCP-сервер (`task2/tcp_server.py`, порт 9002) и TCP-клиент (`task2/tcp_client.py`) на `socket.SOCK_STREAM`. Клиент передает JSON с номером операции и параметрами, сервер вычисляет результат и возвращает ответ.

Поддерживаемые операции:
1. Теорема Пифагора (`a`, `b`).
2. Квадратное уравнение (`a`, `b`, `c`).
3. Площадь трапеции (`a`, `b`, `h`).
4. Площадь параллелограмма (`a`, `h`).

```python
# task2/tcp_server.py (обработка запроса)
req = json.loads(data.decode("utf-8"))
result = calculate(req["variant"], req["params"])
conn.sendall(json.dumps(result, ensure_ascii=False).encode("utf-8"))
```

---

## Задание 3. Раздача HTML-страницы по HTTP

Реализован HTTP-сервер (`task3/http_server.py`, порт 9003) на базе TCP-сокета. На входящий HTTP-запрос сервер читает `task3/index.html` и отправляет ответ со статусом `200 OK`, заголовками `Content-Type: text/html; charset=UTF-8` и `Content-Length`.

```python
headers = [
    "HTTP/1.1 200 OK",
    "Content-Type: text/html; charset=UTF-8",
    f"Content-Length: {len(body_bytes)}",
    "Connection: close",
    "\r\n",
]
client_conn.sendall("\r\n".join(headers).encode("utf-8") + body_bytes)
```

---

## Задание 4. Многопользовательский TCP-чат

Реализован многопоточный сервер чата (`task4/chat_server.py`, порт 9004) и клиент (`task4/chat_client.py`). Каждое подключение обрабатывается в отдельном потоке `threading.Thread`, список клиентов защищен блокировкой `threading.RLock`. Поддерживаются регистрация по нику, широковещательная рассылка сообщений и выход по команде `/exit`.

```python
# task4/chat_server.py (рассылка)
def broadcast(message: str, exclude_sock=None):
    with clients_lock:
        for sock in list(clients.keys()):
            if sock is not exclude_sock:
                sock.sendall((message + "\n").encode("utf-8"))
```

---

## Задание 5. HTTP-сервер GET/POST (журнал оценок)

Реализован веб-сервер `MyHTTPServer` (`task5/web_server.py`, порт 9005) с ручным разбором стартовой строки, заголовков и тела запроса.

Эндпоинты:
- `GET /`: возвращает HTML-страницу с формой и таблицей оценок, сгруппированных по предметам.
- `GET /api/grades`: возвращает оценки в формате JSON.
- `POST /grades`: сохраняет новую оценку по дисциплине и выполняет редирект `303 See Other` на `/`.

---

## Результаты проверки

Запуск общего скрипта тестирования (`python3 run_all_tests.py`):

```text
Задание 1 (UDP сообщения)                      [OK] ПРОЙДЕН
Задание 2 (TCP математика, все варианты)       [OK] ПРОЙДЕН
Задание 3 (HTTP раздача HTML)                  [OK] ПРОЙДЕН
Задание 4 (TCP многопользовательский чат)      [OK] ПРОЙДЕН
Задание 5 (HTTP GET/POST веб-сервер)           [OK] ПРОЙДЕН
```
