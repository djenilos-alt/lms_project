# LMS Project

REST API для управления учебными курсами, уроками и пользователями.

## Технологии

- Python 3.13
- Django 6.1
- Django REST Framework
- PostgreSQL 18
- Redis 7
- Celery
- Simple JWT
- Stripe
- drf-spectacular
- Poetry
- Docker
- Docker Compose

## Структура проекта

- `config` — настройки Django-проекта и конфигурация Celery.
- `materials` — приложение курсов, уроков и платежей.
- `users` — приложение пользователей и управления учетными записями.

## Требования

- Docker Desktop
- Docker Compose

## Настройка окружения

Клонируйте репозиторий:

```bash
git clone https://github.com/djenilos-alt/lms_project.git
cd lms_project

Создайте файл .env на основе шаблона.

Windows PowerShell:
Copy-Item .env.template .env


Заполните .env необходимыми значениями: Django Secret Key, настройки PostgreSQL, параметры Stripe и остальные переменные окружения.

Не публикуйте файл .env и не добавляйте его в Git.
Запуск проекта
Соберите образы:
docker compose build


Запустите все сервисы:
docker compose up -d


Docker Compose запускает следующие сервисы:
- web — Django REST API;
- db — PostgreSQL;
- redis — Redis;
- celery — Celery Worker;
- celery-beat — Celery Beat.
Миграции базы данных применяются автоматически при запуске сервиса web.
Проверка работы
Посмотреть состояние контейнеров:
docker compose ps


Проверить Django:
docker compose exec web python manage.py check


Документация API:
- Swagger: http://localhost:8000/api/docs/
- ReDoc: http://localhost:8000/api/redoc/
- OpenAPI Schema: http://localhost:8000/api/schema/
Тестирование
docker compose exec web python manage.py test


Полезные команды Docker Compose
Просмотр логов всех сервисов:
docker compose logs -f


Просмотр логов Django:
docker compose logs -f web


Просмотр логов Celery Worker:
docker compose logs -f celery


Остановка сервисов:
docker compose down


Остановка сервисов с удалением томов базы данных и Redis:
docker compose down -v


Внимание: команда docker compose down -v удаляет данные PostgreSQL и Redis.
API
Основные группы API:
- /api/courses/ — управление курсами;
- /api/lessons/ — управление уроками;
- /api/users/ — пользователи;
- /api/token/ — получение JWT-токена;
- /api/token/refresh/ — обновление JWT-токена.
Полный список эндпоинтов и схем запросов доступен в Swagger и ReDoc.
Переменные окружения
Пример необходимых настроек находится в .env.template.
Автор
Евгения Лось

Проект разработан в учебных целях.