# Data Import & Quality — Go REST API

Учебный backend-сервис для приёма данных и контроля их качества.

## Автор и роль
- **Никифорович Виктория Викторовна** (Кафедра программной инженерии, 1 группа) — проектирование архитектуры, реализация REST API и бизнес-логики на Go, настройка PostgreSQL и Docker Compose, написание модульных тестов, документации (OpenAPI/Swagger, Postman) и подготовка к защите.

## Цель и пользователи
Сервис предназначен для аналитиков, data engineers и операторов данных. Он принимает наборы клиентских записей, проверяет их и показывает качество до дальнейшей обработки.

## Функции
- Создание и CRUD заданий импорта (`import_jobs`).
- Массовый импорт до 1000 JSON-записей.
- CRUD записей (`data_records`).
- Проверка обязательных полей, email, положительности суммы и дубликатов `external_id` внутри пакета.
- Сохранение причин ошибок и статуса каждой записи.
- Сводка количества корректных/ошибочных записей и процента качества.

## Архитектура
`Handler → Service → Repository → PostgreSQL`
- Handler: HTTP, маршруты, DTO, коды ответа.
- Service: бизнес-правила и валидация.
- Repository: интерфейсы и SQL.
- DI: реализации репозиториев передаются сервису извне.
- БД-запросы принимают `context.Context`.
- DTO отделены от моделей домена.

## Технологии
Go 1.22+, PostgreSQL 16, pgx, REST, Swagger/OpenAPI, Postman, Go testing, Docker Compose.

## Обоснование выбора технологий
- **Go:** хорошо подходит для backend- и REST-сервисов — быстрый запуск, встроенный `net/http`, строгая типизация, удобная передача `context.Context` на уровень БД, высокая скорость обработки JSON-пакетов и простая сборка в один бинарник.
- **PostgreSQL:** обеспечивает надёжное реляционное хранение и ссылочную целостность между таблицами `import_jobs` и `data_records` через внешний ключ с каскадным удалением (`ON DELETE CASCADE`).

## Запуск (Windows PowerShell)
Требуются Go 1.22+ и Docker Desktop.
```powershell
Copy-Item .env.example .env
docker compose up -d
go mod tidy
$env:DATABASE_URL="postgres://postgres:postgres@localhost:5432/data_quality?sslmode=disable"
$env:APP_PORT="8080"
go run ./cmd/api
