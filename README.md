Data Import & Quality — Go REST API

Учебный backend-сервис для приёма данных и контроля их качества.

Цель и пользователи

Сервис предназначен для аналитиков, data engineers и операторов данных. Он принимает наборы клиентских записей, проверяет их и показывает качество до дальнейшей обработки.

Команда и роли

Никифорович Виктория — Backend-разработка (Go, PostgreSQL), проектирование архитектуры и REST API, написание тестов и документации. (Если работаете в группе, добавь сюда остальных участников и их реальные роли.)

Функции

Создание и CRUD заданий импорта (import_jobs).

Массовый импорт до 1000 JSON-записей.

CRUD записей (data_records).

Проверка обязательных полей, email, положительности суммы и дубликатов external_id внутри пакета.

Сохранение причин ошибок и статуса каждой записи.

Сводка количества корректных/ошибочных записей и процента качества.

Обоснование выбора технологий

Почему Go: быстрая компиляция в один бинарник, высокая производительность при парсинге и валидации пакетов JSON, строгая типизация, встроенная поддержка HTTP-сервера (net/http), удобная работа с контекстом отмены/таймаутов (context.Context) и простая модель тестирования.

Почему PostgreSQL: надёжная реляционная СУБД с поддержкой внешних ключей (ON DELETE CASCADE) для связи заданий импорта и записей, а также типов массивов (TEXT[]) для хранения списка ошибок валидации.

Архитектура

Handler → Service → Repository → PostgreSQL

Handler: HTTP, маршруты, DTO, коды ответа.

Service: бизнес-правила и валидация.

Repository: интерфейсы и SQL.

DI: реализации репозиториев передаются сервису извне.

БД-запросы принимают context.Context.

DTO отделены от моделей домена.

Технологии

Go 1.22+, PostgreSQL 16, pgx, REST, Swagger/OpenAPI, Postman, Go testing, Docker Compose.

Запуск (Windows PowerShell)

Требуются Go 1.22+ и Docker Desktop.

Copy-Item .env.example .env
docker compose up -d
gofmt -w .
go mod tidy
$env:DATABASE_URL="postgres://postgres:postgres@localhost:5432/data_quality?sslmode=disable"
$env:APP_PORT="8080"
go run ./cmd/api

Миграция migrations/001_init.sql автоматически выполняется при первом создании контейнера. Проверка: http://localhost:8080/health Swagger UI: http://localhost:8080/docs OpenAPI YAML: http://localhost:8080/openapi.yaml

API

Метод

URL

Назначение

GET

/health

Проверка сервиса

POST

/api/import

Массовый импорт и валидация

GET, POST

/api/import-jobs

Список / создание заданий

GET, PUT, DELETE

/api/import-jobs/{id}

CRUD задания

GET, POST

/api/import-jobs/{id}/records

Записи задания

GET, PUT, DELETE

/api/records/{id}

CRUD записи

GET

/api/import-jobs/{id}/quality

Сводка качества

Пример

POST http://localhost:8080/api/import

{
  "file_name": "customers.csv",
  "records": [
    {"external_id":"C001","customer_name":"Aruzhan","email":"aruzhan@example.com","amount":1500},
    {"external_id":"C002","customer_name":"","email":"wrong-email","amount":-20},
    {"external_id":"C003","customer_name":"Dias","email":"dias@example.com","amount":2500}
  ]
}

Ожидаемо: всего 3 записи, корректных 2, ошибочных 1. Ошибочные записи не теряются: они сохраняются со статусом invalid и validation_errors.

Коды ответов

200 — чтение; 201 + Location — создание; 204 — изменение/удаление; 400 — неверные данные; 404 — объект не найден; 500 — внутренняя ошибка. Ошибки возвращаются в едином формате {"error":"..."}.

Тесты

go test -v ./...

Тесты сервиса проверяют подсчёт валидных/невалидных строк, обязательность имени файла и процент качества. Коллекция Postman находится в postman/.

Сценарий защиты

Показать архитектуру и связь таблиц.

Открыть Swagger (/docs).

Выполнить POST /api/import с корректной и ошибочной строками.

Показать validation_errors и /quality.

Показать GET, PUT, DELETE для двух сущностей.

Показать HTTP 400 и 404.

Ограничения

В текущей версии входной формат — JSON, физическая загрузка CSV/XLSX не реализована. Дубликаты проверяются внутри одного импортируемого пакета. Для production можно добавить multipart CSV/XLSX, очереди, JWT, аудит и расширяемые правила качества.

Git

Историю нужно создать в собственном репозитории несколькими реальными коммитами:

git init
git add .
git commit -m "chore: initialize Go project"
git add .
git commit -m "feat: implement import jobs and records"
git add .
git commit -m "feat: add quality validation and summary"
git add .
git commit -m "test: add service tests and API docs"

