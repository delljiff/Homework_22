# Название проекта

Проект "Интернет-магазин"

## Технологии

- Python 
- Django
- HTML / CSS 

## Запуск проекта

1. Клонируйте репозиторий:
   ```bash
   git clone <URL_РЕПОЗИТОРИЯ>
   cd <НАЗВАНИЕ_ПАПКИ>
   ```

2. Создайте и активируйте виртуальное окружение:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux / macOS
   venv\Scripts\activate     # Windows
   ```

3. Установите зависимости (Poetry сам создаст виртуальное окружение):
   ```bash
   poetry install
   ```

4. Запустите сервер:
   ```bash
   python manage.py runserver
   ```

После запуска проект будет доступен по адресу: `http://127.0.0.1:8000/`
