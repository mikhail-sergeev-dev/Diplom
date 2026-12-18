# Интернет-магазин на Django

Дипломный проект: учебный интернет-магазин с каталогом, корзиной, купонами, оформлением заказов и уведомлениями по email.

## Что реализовано

- каталог товаров с категориями и фильтрами;
- корзина на сессиях с сохранением в cookies;
- купоны на скидку;
- оформление заказов и список позиций;
- фоновая отправка писем через Celery и API Яндекс Почты;
- административная панель Django;
- запуск через Docker.

## Стек

Python, Django, Django REST Framework, django-filter, PostgreSQL, Celery, Pillow, Docker.

## Запуск

Нужен Python 3.12+ и PostgreSQL.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt

cp config.example.json config.json
# Заполните SECRET_KEY, параметры PostgreSQL и доступы к Яндекс Почте
python myshop/manage.py migrate
python myshop/manage.py runserver
```

Конфигурация читается из `config.json` в корне репозитория. Другой путь можно задать переменной `DJANGO_CONFIG`.

Для фоновых задач Celery нужен запущенный брокер:

```bash
celery -A myshop worker -l info
```

Команду нужно выполнять из каталога `myshop` с настроенным `DJANGO_SETTINGS_MODULE=myshop.settings`.

### Docker

Сборка выполняется из корня репозитория:

```bash
docker build -f myshop/Dockerfile -t django-shop .
docker run --rm -p 8000:8000 \
  -v "$(pwd)/config.json:/app/config.json:ro" \
  django-shop
```

В контейнере приложение слушает `http://localhost:8000`.

## Ограничения

Это учебный проект, а не production-решение. Настройки Django содержат `DEBUG=True` и `ALLOWED_HOSTS=['*']`; для реального запуска нужны отдельные настройки безопасности, полноценные тесты и нормальная схема миграций/развёртывания. Пароли и ключи не должны коммититься — используйте `config.example.json` как шаблон.
