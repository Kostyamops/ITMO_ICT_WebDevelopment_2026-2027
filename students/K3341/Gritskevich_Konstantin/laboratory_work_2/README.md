# Лабораторная работа 2. Простой сайт на Django

Студент: Грицкевич Константин Олегович, группа K3341.  
Вариант 4: Список туров туристической фирмы.

## Запуск

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 manage.py migrate
python3 manage.py seed_tours
python3 manage.py runserver 8000
```

## Учетные данные (после seed_tours)
- Администратор: `admin` / `admin123`
- Пользователь: `ivan_petrov` / `ivan123`

## Тесты

```bash
python3 manage.py test
```
