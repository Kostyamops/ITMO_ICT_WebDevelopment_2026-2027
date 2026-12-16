# Лабораторная работа 1. Работа с сокетами

Студент: Грицкевич Константин Олегович, группа K3341.

## Структура

```text
laboratory_work_1/
├── README.md
├── run_all_tests.py      # Автотесты всех заданий
├── task1/                # UDP обмен сообщениями (порт 9001)
├── task2/                # TCP математические вычисления (порт 9002)
├── task3/                # HTTP раздача index.html (порт 9003)
├── task4/                # Многопользовательский TCP-чат (порт 9004)
└── task5/                # HTTP-сервер GET/POST журнала оценок (порт 9005)
```

## Запуск автотестов

```bash
python3 run_all_tests.py
```

## Ручной запуск заданий

- **Задание 1 (UDP):** `python3 task1/udp_server.py` и `python3 task1/udp_client.py`
- **Задание 2 (TCP):** `python3 task2/tcp_server.py` и `python3 task2/tcp_client.py`
- **Задание 3 (HTTP):** `python3 task3/http_server.py` и `python3 task3/client.py` (или `http://127.0.0.1:9003`)
- **Задание 4 (Чат):** `python3 task4/chat_server.py` и несколько клиентов `python3 task4/chat_client.py`
- **Задание 5 (Журнал оценок):** `python3 task5/web_server.py` и `http://127.0.0.1:9005` (или `python3 task5/test_client.py`)
