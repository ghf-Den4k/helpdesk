# HelpDesk АСУ 🏥

Система управления заявками для отдела АСУ больницы (поликлиники) с Telegram-ботом.

## Стек

- **Backend**: Python 3.11, FastAPI, SQLAlchemy 2.0 (async)
- **БД**: PostgreSQL 16
- **Очередь**: Celery + Redis
- **Telegram**: aiogram 3 (регистрация, создание заявок, уведомления)
- **Frontend**: Jinja2 шаблоны

---

## Быстрый старт (локально / для разработки)

```bash
# 1. Распакуйте архив и перейдите в папку
cd helpdesk

# 2. Создайте .env
cp .env.example .env
# Отредактируйте .env — вставьте токен бота

# 3. Создайте папки для статики
mkdir -p app/static/css app/static/js

# 4. Запустите
docker compose up -d

# 5. Откройте http://localhost:8000
```

---

## Деплой на сервер (продакшн)

### Требования к серверу
- Ubuntu 22.04 LTS (или Astra Linux)
- 2+ CPU, 4 GB RAM, 50 GB SSD
- Открытые порты: 80, 443 (если нужен HTTPS)

---

### Шаг 1 — Установите Docker на сервере

```bash
ssh user@YOUR_SERVER_IP

curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker
```

---

### Шаг 2 — Загрузите проект на сервер

```bash
# С вашего компьютера:
scp helpdesk.tar.gz user@YOUR_SERVER_IP:/opt/

# На сервере:
ssh user@YOUR_SERVER_IP
cd /opt && tar -xzf helpdesk.tar.gz
cd helpdesk
mkdir -p app/static/css app/static/js
```

---

### Шаг 3 — Настройте переменные окружения

```bash
cp .env.example .env
nano .env
```

```env
DB_PASSWORD=очень_надёжный_пароль

# Случайная строка — сгенерируйте командой: openssl rand -hex 32
SECRET_KEY=вставьте_сюда_случайную_строку

# Токен от @BotFather
TELEGRAM_BOT_TOKEN=123456789:AABBcc...
```

---

### Шаг 4 — Настройте Nginx

```bash
sudo apt install nginx -y
sudo nano /etc/nginx/sites-available/helpdesk
```

```nginx
server {
    listen 80;
    server_name YOUR_SERVER_IP;

    client_max_body_size 10M;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/helpdesk /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx && sudo systemctl enable nginx
```

---

### Шаг 5 — Запустите

```bash
cd /opt/helpdesk
docker compose build
docker compose up -d
docker compose ps   # все 4 контейнера должны быть running
```

Откройте: `http://YOUR_SERVER_IP`

---

### Шаг 6 — Автозапуск после перезагрузки

```bash
sudo nano /etc/systemd/system/helpdesk.service
```

```ini
[Unit]
Description=HelpDesk АСУ
Requires=docker.service
After=docker.service

[Service]
WorkingDirectory=/opt/helpdesk
ExecStart=/usr/bin/docker compose up
ExecStop=/usr/bin/docker compose down
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable helpdesk
sudo systemctl start helpdesk
```

---

### HTTPS (если есть домен)

```bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d helpdesk.hospital
```

---

### Резервное копирование БД

```bash
sudo mkdir -p /opt/backups
sudo nano /opt/backup-helpdesk.sh
```

```bash
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M)
docker exec helpdesk-db-1 pg_dump -U helpdesk helpdesk > /opt/backups/helpdesk_$DATE.sql
find /opt/backups -name "helpdesk_*.sql" -mtime +30 -delete
```

```bash
chmod +x /opt/backup-helpdesk.sh
# Добавить в cron — каждый день в 3:00:
crontab -e
# Вставить строку:
0 3 * * * /opt/backup-helpdesk.sh
```

---

## Telegram-бот

### Создание
1. Откройте [@BotFather](https://t.me/BotFather)
2. `/newbot` → придумайте имя и username
3. Скопируйте токен в `.env`

### Возможности
- **Регистрация** — ФИО, телефон, должность, корпус (прямо в Telegram, без веб-интерфейса)
- **Создание заявки** — пошагово: категория → корпус → кабинет → описание (необязательно)
- **Мои заявки** — последние 10 со статусами
- **Уведомления** — изменение статуса, назначение специалиста, критические инциденты

---

## Тестовые аккаунты (веб-интерфейс)

| Логин  | Пароль   | Роль              |
|--------|----------|-------------------|
| admin  | admin123 | Администратор     |
| ivanov | spec123  | Специалист АСУ    |
| petrov | user123  | Сотрудник         |

⚠️ **Смените пароли после первого входа!**

---

## Полезные команды

```bash
docker compose logs app -f          # логи приложения
docker compose logs celery -f       # логи фоновых задач
docker compose restart app          # перезапустить приложение
docker compose down && docker compose up -d   # полный перезапуск
docker exec -it helpdesk-db-1 psql -U helpdesk  # войти в БД
```
