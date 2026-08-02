# 🧠 Трекер полезных привычек

[![Python](https://img.shields.io/badge/Python-3.12%2B-blue?logo=python)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-6.0-green?logo=django)](https://www.djangoproject.com/)
[![DRF](https://img.shields.io/badge/DRF-3.17-red)](https://www.django-rest-framework.org/)
[![Celery](https://img.shields.io/badge/Celery-5.6-brightgreen?logo=celery)](https://docs.celeryq.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue?logo=postgresql)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-8.0-red?logo=redis)](https://redis.io/)

---

## 📖 О проекте

Бэкенд-часть SPA-приложения для **трекинга полезных привычек**, вдохновленная книгой Джеймса Клира «Атомные привычки».

Проект позволяет пользователям:
- Создавать и управлять своими привычками.
- Отслеживать выполнение привычек.
- Получать напоминания в Telegram.
- Делиться привычками с сообществом.

---

## 🚀 Основные возможности

- **Регистрация и авторизация** пользователей (JWT).
- **CRUD** для привычек с валидацией по правилам атомных привычек.
- **Пагинация** (по 5 привычек на страницу).
- **Публичные привычки** — просмотр чужих привычек.
- **Интеграция с Telegram** для отправки напоминаний.
- **Фоновая обработка** через Celery + Redis.
- **Документация API** (Swagger/ReDoc).

---

## 🛠 Технологии

| Компонент       | Технология                      |
|-----------------|--------------------------------|
| Бэкенд          | Django 6.0, Django REST Framework 3.17 |
| База данных     | PostgreSQL 16                  |
| Кэширование     | Redis 8.0                      |
| Очереди задач   | Celery 5.6                     |
| Аутентификация  | JWT (Simple JWT)               |
| Документация    | drf-yasg (Swagger)             |
| Управление зависимостями | Poetry              |

---

Бэкенд-часть SPA-приложения для трекинга привычек.


## Установка
1. Клонируйте репозиторий
2. Установите зависимости: `poetry install --no-root`
3. Настройте `.env` файл
4. Выполните миграции: `poetry run python manage.py migrate`
5. Запустите сервер: `poetry run python manage.py runserver`


📄 Документация API

Swagger UI: http://127.0.0.1:8000/swagger/

ReDoc: http://127.0.0.1:8000/redoc/


📜 Лицензия
MIT

👨‍💻 Автор
Ivan Sokolskiy

📧 gladtycoon@gmail.com

📅 2026





⭐ Если проект помог — поставь звезду на GitHub!