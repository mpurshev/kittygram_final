# Kittygram

## Локальный запуск из исходников

Скопируйте `.env.example` в `.env`, задайте собственные `POSTGRES_PASSWORD` и `DJANGO_SECRET_KEY`. Если `.env` уже существует, используйте его.

```sh
docker compose up --build -d
docker compose ps -a
docker compose exec backend python manage.py createsuperuser
```

Приложение доступно на `http://localhost:9000`, админка — на `http://localhost:9000/admin/`. Контейнер `frontend` копирует сборку React в том `static` и штатно завершается с кодом `0`. Если сервис не запустился, проверьте `docker compose logs db backend frontend gateway`.

Чтобы проверить сохранность данных, создайте карточку с фото и выполните `docker compose down`, затем `docker compose up -d`. Именованные тома сохранят запись и файл.

## GitHub Actions и Docker Hub

В настройках репозитория GitHub задайте переменную Actions `DOCKERHUB_USERNAME` и секреты `DOCKERHUB_TOKEN`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`. Токен Docker Hub должен иметь право записи в репозитории образов. Для уведомлений откройте чат с ботом и запустите его командой `/start`.

Workflow проверяет Python-код Ruff, запускает тест Django на PostgreSQL, тесты структуры и тест React. После успешных проверок пуша в `main` workflow публикует образы `kittygram_backend`, `kittygram_frontend` и `kittygram_gateway` для `linux/amd64` и `linux/arm64` с тегами `latest` и SHA коммита. После успешной публикации отправляется уведомление в Telegram. При изменении `.github/workflows/main.yml` обновляйте его копию `kittygram_workflow.yml`.

Чтобы проверить опубликованные образы, укажите `DOCKERHUB_USERNAME` в `.env` и выполните:

```sh
docker compose down
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

При необходимости укажите `KITTYGRAM_TAG` с SHA нужного коммита. Оба Compose-файла по умолчанию используют одинаковые тома при запуске из одного каталога.

## Автотесты для серверной сдачи

В корне репозитория создайте файл tests.yml со следующим содержимым:
```yaml
repo_owner: ваш_логин_на_гитхабе
kittygram_domain: полная ссылка (https://доменное_имя) на ваш проект Kittygram
taski_domain: полная ссылка (https://доменное_имя) на ваш проект Taski
dockerhub_username: ваш_логин_на_докерхабе
EDU_PROVISIONING_ID: идентификатор выделенного ресурса
```

Для запуска полного комплекта тестов создайте виртуальное окружение, установите зависимости из `backend/requirements.txt` и выполните `pytest` в корне репозитория.

## Чек-лист для проверки перед отправкой задания

- Проект Taski доступен по доменному имени, указанному в `tests.yml`.
- Проект Kittygram доступен по доменному имени, указанному в `tests.yml`.
- Пуш в ветку main запускает тестирование и деплой Kittygram, а после успешного деплоя вам приходит сообщение в телеграм.
- В корне проекта есть файл `kittygram_workflow.yml`.
