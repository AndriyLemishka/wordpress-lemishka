# Розгортання WordPress із використанням Docker Compose

Розрахунково-графічна робота з дисципліни **«Операційні системи»** (НУ «Львівська політехніка», кафедра САП, група ПП-24, Лемішка А.А.).

## Архітектура

Стек складається з трьох ізольованих контейнерів у спільній bridge-мережі `app-network`:

- **`db-lemishka`** (`mysql:8.0`) — база даних MySQL зі збереженням стану у томі `dbdata` та плагіном автентифікації `mysql_native_password`.
- **`wordpress-lemishka`** (`wordpress:5.1.1-fpm-alpine`) — обробник PHP-FPM на порту `9000` зі спільним томом `wordpress` (`/var/www/html`).
- **`webserver-lemishka`** (`nginx:1.15.12-alpine`) — зворотний проксі Nginx на портах `80` та `443` із примусовим редіректом HTTP `301` → HTTPS та SSL-сертифікатом OpenSSL.

## Швидкий старт

1. Додайте локальний домен у файл `hosts` (`/etc/hosts` на Linux або `C:\Windows\System32\drivers\etc\hosts` на Windows):
   ```text
   127.0.0.1 andrii-lemishka.local www.andrii-lemishka.local
   ```
2. Згенеруйте самопідписний SSL-сертифікат у `nginx-conf/`:
   ```bash
   cd nginx-conf
   openssl genrsa -out andrii-lemishka.key 2048
   openssl req -new -x509 -key andrii-lemishka.key -out andrii-lemishka.crt -days 365
   ```
3. Створіть `.env` на основі `.env.example` із власними паролями.
4. Запустіть контейнери:
   ```bash
   docker compose up -d
   docker compose ps
   ```
5. Відкрийте `https://andrii-lemishka.local` у браузері та завершіть інсталяцію WordPress.
