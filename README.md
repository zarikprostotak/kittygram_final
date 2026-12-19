# Kittygram

В приложении можно зарегистрироваться, добавлять фотографии котов и отмечать их достижения. Nginx раздаёт React, загруженные файлы и статику Django, а запросы к API и админке передаёт Gunicorn.

## Локальный запуск

Нужны Docker и Docker Compose v2. В корне проекта выполните команду `cp .env.example .env`. Замените оба значения `replace_me` разными случайными строками, например результатами двух вызовов `openssl rand -hex 32`. Не добавляйте .env в Git.

```bash
docker compose up -d --build
docker compose ps -a
docker compose exec backend python manage.py createsuperuser
```

Откройте http://localhost:9000/ или http://localhost:9000/admin/. Контейнер frontend копирует сборку и завершает работу со статусом 0. Бэкенд применяет миграции и собирает статику при запуске. Том pg_data сохраняет базу PostgreSQL, media хранит фотографии, static содержит файлы React и Django. Для остановки без удаления данных выполните `docker compose down`.

## Проверка

```bash
docker compose exec backend python manage.py test
docker compose config -q
```

Для тестов интерфейса используйте Node.js 22 в каталоге frontend. Выполните `npm ci`, затем `npm test -- --watchAll=false --runInBand`. Для проверки Python запустите `ruff check backend` в корне.

## GitHub Actions

При пуше в main или ручном запуске workflow проверяет Python с помощью Ruff, запускает тесты Django с PostgreSQL и тесты React. После успешных проверок собираются образы kittygram_backend, kittygram_frontend и kittygram_gateway.

В Settings → Secrets and variables → Actions укажите DOCKER_USERNAME и DOCKER_PASSWORD (токен Docker Hub с правами чтения и записи). Для уведомлений нужны TELEGRAM_TO (идентификатор чата) и TELEGRAM_TOKEN (токен бота). Без соответствующих секретов шаги публикации и уведомления пропускаются. После настройки запустите workflow вручную во вкладке Actions.

Для запуска готовых образов укажите DOCKER_USERNAME в .env и выполните команды ниже.

```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

Для внешней проверки заполните tests.yml по образцу tests.example.yml. Укажите фактические адреса развёрнутых сервисов и имя владельца публичных образов.
