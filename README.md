# Kittygram

Kittygram — сервис для публикации фотографий и достижений котов. React обслуживается через Nginx, API работает на Django REST Framework и хранит данные в PostgreSQL.

## Запуск локально

Скопируйте `.env.example` в `.env` и заполните `POSTGRES_PASSWORD` и `DJANGO_SECRET_KEY` случайными значениями. Для генерации каждого значения можно использовать `openssl rand -hex 32`.

```bash
cp .env.example .env
# Заполните значения в .env.
docker compose up -d --build
docker compose exec backend python manage.py createsuperuser
```

Фронтенд открывается на [localhost:9000](http://localhost:9000/), админка — на [localhost:9000/admin/](http://localhost:9000/admin/). При старте backend применяет миграции и собирает статику Django, а контейнер frontend копирует собранное приложение в том `static`. Фотографии хранятся в томе `media`, данные PostgreSQL — в `pg_data`.

## GitHub Actions

Пуш в `main` запускает Ruff и тесты Django и React. После успешных тестов GitHub Actions публикует три образа с тегом `latest` и отправляет сообщение в Telegram после публикации всех трёх.

Добавьте в **Settings → Secrets and variables → Actions** секреты репозитория.

| Секрет | Значение |
| --- | --- |
| `DOCKERHUB_USERNAME` | Логин на Docker Hub |
| `DOCKERHUB_TOKEN` | Токен Docker Hub с правом записи |
| `TELEGRAM_TOKEN` | Токен Telegram-бота |
| `TELEGRAM_TO` | ID чата, в котором бот принимает сообщения |

Начните диалог с ботом и сделайте публичными репозитории `kittygram_backend`, `kittygram_frontend` и `kittygram_gateway` в Docker Hub. Если секреты добавлены после первого пуша, выберите **Run workflow** на вкладке **Actions**.

## Развёртывание рядом с Taski

Перенесите на сервер `docker-compose.production.yml` и создайте рядом `.env` по примеру. Укажите в нём логин `DOCKERHUB_USERNAME` и домен Kittygram в `DJANGO_ALLOWED_HOSTS` без схемы и порта. Используйте отдельную директорию для Kittygram, чтобы Docker Compose создал для него собственные контейнеры и тома.

```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

На серверном Nginx добавьте отдельный виртуальный хост для домена Kittygram. В HTTPS-блоке этого хоста добавьте следующий `location`. Используйте фактический порт из `KITTYGRAM_PORT`, по умолчанию это 9000.

```nginx
location / {
    proxy_pass http://127.0.0.1:9000;
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Проверьте конфигурацию командой `sudo nginx -t` и примените её через `sudo systemctl reload nginx`. Для установки новой версии повторите `pull` и `up -d`.

## Проверки

Из корня репозитория в виртуальном окружении Python 3.10 выполните:

```bash
python -m pip install -r backend/requirements.txt ruff==0.9.10
ruff check backend
python backend/manage.py test cats
cd frontend
npm ci
npm test -- --watchAll=false --runInBand
```

Приёмочные тесты Практикума запускаются командой `python -m pytest` из корня репозитория после публикации образов и развёртывания обоих проектов. В файле `tests.yml` указываются `repo_owner`, `kittygram_domain` и `taski_domain` с адресами HTTPS, а также `dockerhub_username`.
