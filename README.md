<div align="center">

# 🐱 Kittygram

**Веб-приложение для публикации фотографий котов и информации о них**

[![Main Kittygram workflow](https://github.com/rekacold/kittygram_final/actions/workflows/main.yml/badge.svg)](https://github.com/rekacold/kittygram_final/actions/workflows/main.yml)

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.1.1-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/DRF-3.15.2-A30000?logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-13-4169E1?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-1.22-009639?logo=nginx&logoColor=white)

</div>

---

## 📑 Содержание

- [Описание](#-описание)
- [Возможности](#-возможности)
- [Стек](#-стек)
- [Архитектура](#-архитектура)
- [Запуск локально](#-запуск-локально)
- [Переменные окружения](#-переменные-окружения)
- [Деплой на сервер](#-деплой-на-сервер)
- [CI/CD](#-cicd)
- [Telegram-уведомления](#-telegram-уведомления)
- [Автор](#-автор)

---

## 📝 Описание

**Kittygram** — веб-приложение для публикации фотографий котов и информации о них. Пользователи добавляют записи о питомцах (имя, окраска, достижения), загружают фото и просматривают чужие публикации.

## ✨ Возможности

- 🔐 Регистрация и авторизация пользователей
- 🐈 Добавление записей о котах: имя, окраска, достижения, фото
- 📸 Загрузка фотографий питомцев
- 📰 Лента публикаций и просмотр чужих записей
- 🔌 REST API (Django REST Framework + Djoser)
- ⚙️ Админ-панель Django

## 🛠 Стек

| Слой | Технологии |
|---|---|
| **Backend** | Python 3.12 · Django 5.1.1 · DRF 3.15.2 · Djoser 2.3.1 · Gunicorn 25.3.0 |
| **Frontend** | React · Node.js 18 |
| **БД** | PostgreSQL 13 |
| **Инфраструктура** | Docker · Docker Compose · Nginx 1.22 |
| **CI/CD** | GitHub Actions · Docker Hub · Telegram Bot API |

## 🏗 Архитектура

```
        ┌─────────────────────────────────────────────────────────┐
        │                     Браузер (клиент)                     │
        └────────────────────────────┬────────────────────────────┘
                                     │ HTTPS :443
                                     ▼
        ┌─────────────────────────────────────────────────────────┐
        │   Хостовый Nginx (Ubuntu) — Terminator SSL (Let's Encrypt)│
        │   proxy_pass → 127.0.0.1:9000                            │
        └────────────────────────────┬────────────────────────────┘
                                     │ HTTP :9000
                                     ▼
┌────────────────────────────────────────────────────────────────────────┐
│                     Docker Compose (kittygram)                          │
│                                                                         │
│   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐                │
│   │   gateway    │   │   backend    │   │     db       │                │
│   │    nginx     │──▶│    Django    │──▶│  PostgreSQL  │                │
│   │  :80 → :9000 │   │   Gunicorn   │   │    :5432     │                │
│   └──────┬───────┘   │    :8000     │   └──────────────┘                │
│          │           └──────────────┘                                   │
│          │ /static/, /media/                                            │
│          ▼                                                              │
│   ┌──────────────┐                                                      │
│   │  static_vol  │◀── collectstatic (backend) + cp (frontend)          │
│   │  media_vol   │◀── upload фото (backend)                           │
│   └──────────────┘                                                      │
│                                                                         │
│   ┌──────────────┐                                                      │
│   │  frontend    │  one-shot: cp build → /static (и завершается)      │
│   └──────────────┘                                                      │
└────────────────────────────────────────────────────────────────────────┘
```

## 🚀 Запуск локально

### Docker (рекомендуется)

```bash
git clone git@github.com:Nergal-19/kittygram_final.git
cd kittygram_final
cp .env.example .env
docker compose up -d
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py collectstatic --noinput
docker compose exec backend cp -r /app/collected_static/. /static/static/
```

> 🌐 Приложение: **http://localhost:9000**  
> ⚙️ Админка: **http://localhost:9000/admin/**

### Без Docker (только backend)

```bash
python -m venv venv && source venv/bin/activate
pip install -r backend/requirements.txt
cd backend
python manage.py migrate
python manage.py runserver
```

> 💡 Для запуска без Docker нужна доступная PostgreSQL: в `.env` задайте `POSTGRES_HOST=127.0.0.1`.

## 🔧 Переменные окружения

Скопируйте `.env.example` → `.env` и заполните:

| Переменная | Назначение | Пример |
|---|---|---|
| `POSTGRES_DB` | имя базы данных | `kittygram` |
| `POSTGRES_USER` | пользователь БД | `kittygram_user` |
| `POSTGRES_PASSWORD` | пароль | `kittygram_password` |
| `POSTGRES_HOST` | адрес БД | `db` (Docker) / `127.0.0.1` (локально) |
| `POSTGRES_PORT` | порт | `5432` |
| `DJANGO_ALLOWED_HOSTS` | разрешённые `Host` (через запятую) | `localhost,127.0.0.1,kittycombo.duckdns.org` |
| `DJANGO_DEBUG` | debug-режим | `False` на сервере |
| `DJANGO_CSRF_TRUSTED_ORIGINS` | доверенные origin'ы для CSRF | `https://kittycombo.duckdns.org` |

<details>
<summary>📋 Пример <code>.env</code> для продакшена</summary>

```env
POSTGRES_DB=kittygram
POSTGRES_USER=kittygram_user
POSTGRES_PASSWORD=kittygram_password
POSTGRES_HOST=db
POSTGRES_PORT=5432
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1,kittycombo.duckdns.org
DJANGO_DEBUG=False
DJANGO_CSRF_TRUSTED_ORIGINS=https://kittycombo.duckdns.org
```

</details>

## 🌍 Деплой на сервер

### 1. Подготовка сервера (один раз)

```bash
mkdir -p ~/kittygram
# положить в ~/kittygram/.env продакшен-значения (см. выше)
```

### 2. Nginx на хосте

Проксирует **все** запросы домена на `127.0.0.1:9000`:

```nginx
server {
    server_name kittycombo.duckdns.org;

    location / {
        proxy_set_header Host $http_host;
        proxy_pass http://127.0.0.1:9000;
    }

    listen 443 ssl;
    ssl_certificate     /etc/letsencrypt/live/kittycombo.duckdns.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/kittycombo.duckdns.org/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}
```

### 3. Ручной деплой

<details>
<summary>Команды для ручного обновления на сервере</summary>

```bash
cd ~/kittygram
sudo docker compose -f docker-compose.production.yml pull
sudo docker compose -f docker-compose.production.yml up -d --force-recreate
sudo docker compose -f docker-compose.production.yml exec -T backend python manage.py migrate
sudo docker compose -f docker-compose.production.yml exec -T backend python manage.py collectstatic --noinput
sudo docker compose -f docker-compose.production.yml exec -T backend cp -r /app/collected_static/. /static/static/
```

</details>

## 🤖 CI/CD

Workflow: **`.github/workflows/main.yml`**. Триггер — `push` в `main`.

### Пайплайн

| # | Job | Что делает |
|---|---|---|
| 1 | 🧪 `tests` | `flake8 backend/`, `manage.py test`, `npm test` |
| 2 | 🐳 `build_and_push_*` | Сборка и пуш образов `backend`, `frontend`, `gateway` в Docker Hub |
| 3 | 🚀 `deploy` | `scp` compose → сервер, `ssh`: `pull`, `up -d`, `migrate`, `collectstatic`, `cp` в volume |
| 4 | 📨 `send_message` | Уведомление в Telegram |

### 🔐 GitHub Secrets

| Секрет | Значение |
|---|---|
| `DOCKER_USERNAME` | логин Docker Hub |
| `DOCKER_PASSWORD` | пароль / Personal Access Token Docker Hub |
| `HOST` | IP сервера |
| `USER` | пользователь SSH (`ubuntu`) |
| `SSH_KEY` | приватный SSH-ключ (целиком, без passphrase) |
| `SSH_KEY_PASSPHRASE` | парольная фраза (если ключ с паролем; иначе пусто) |
| `TELEGRAM_TOKEN` | токен бота от @BotFather |
| `TELEGRAM_TO` | ваш chat_id (число) |

## 📨 Telegram-уведомления

1. В Telegram: **@BotFather** → `/newbot` → имя + username (`..._bot`)
2. Скопировать токен → GitHub Secret `TELEGRAM_TOKEN`
3. Узнать свой `chat_id` (например, через **@userinfobot**) → Secret `TELEGRAM_TO`
4. Написать боту `/start` — иначе Telegram не даст отправить сообщение

> После успешного деплоя в Telegram приходит **«Деплой успешно выполнен!»**

## 📂 Структура проекта

```
kittygram_final/
├── .github/workflows/main.yml     # 🔁 CI/CD
├── backend/                       # 🐍 Django + DRF
│   ├── Dockerfile
│   ├── requirements.txt
│   └── kittygram_backend/
├── frontend/                      # ⚛️ React
│   ├── Dockerfile
│   └── src/
├── nginx/                         # 🌐 gateway (nginx)
│   ├── Dockerfile
│   └── nginx.conf
├── docker-compose.yml             # 🏠 локальный запуск (build)
├── docker-compose.production.yml  # ☁️ деплой (pull с Docker Hub)
├── .env.example                   # 📋 шаблон переменных
├── tests.yml                      # ✅ данные для ревью
└── kittygram_workflow.yml         # 📄 копия main.yml
```

---

<div align="center">

### 👨‍💻 Автор

**rekdcold** — [github.com/rekacold](https://github.com/rekacold)

🐾 Сделано с любовью к котам

</div>
