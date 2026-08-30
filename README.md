# Sales Tracker Service

Backend-сервис для учёта и анализа доходов и расходов на Go.

Приложение позволяет создавать финансовые записи, редактировать и удалять их, получать список с фильтрацией, сортировкой и пагинацией, рассчитывать агрегированную статистику и экспортировать данные в CSV.

Для хранения данных используется **PostgreSQL**. Приложение предоставляет REST API и простой web-интерфейс.

## Возможности

* учёт доходов и расходов;
* создание финансовых записей;
* получение записи по ID;
* редактирование записей;
* удаление записей;
* фильтрация по периоду;
* фильтрация по типу операции;
* фильтрация по категории;
* сортировка результатов;
* пагинация через `limit` и `offset`;
* агрегированная аналитика;
* расчёт суммы;
* расчёт среднего значения;
* подсчёт количества записей;
* расчёт медианы;
* расчёт 90-го процентиля;
* экспорт данных в CSV;
* PostgreSQL migrations;
* Docker;
* Docker Compose;
* автоматизация через Makefile;
* простой web-интерфейс.

## Архитектура

Приложение разделено на несколько уровней:

```text
HTTP
 │
 ▼
Transport
 │
 ▼
Service
 │
 ▼
Repository
 │
 ▼
PostgreSQL
```

### Transport

HTTP-слой отвечает за:

* обработку HTTP-запросов;
* работу с JSON;
* параметры URL;
* query parameters;
* HTTP status codes;
* формирование ответов;
* CSV-экспорт.

### Service

Содержит бизнес-логику:

* валидацию типа финансовой операции;
* проверку суммы;
* проверку категории;
* проверку даты операции;
* подготовку данных перед передачей в repository.

### Repository

Отвечает за работу с PostgreSQL:

* создание записей;
* чтение;
* обновление;
* удаление;
* фильтрацию;
* сортировку;
* пагинацию;
* выполнение аналитических SQL-запросов.

### Domain

Содержит основные модели приложения:

* финансовую запись;
* параметры фильтрации;
* параметры аналитики;
* результат аналитических вычислений.

### DTO

Отдельные структуры используются для входных данных API при создании и обновлении записей.

## Финансовая запись

Каждая запись содержит:

```text
id
type
amount
category
description
occurred_at
created_at
updated_at
```

### Тип операции

Поддерживаются два типа:

```text
income
expense
```

где:

* `income` — доход;
* `expense` — расход.

### Валидация

При создании или изменении записи проверяется:

* `type` должен быть `income` или `expense`;
* `amount` не может быть отрицательным;
* `category` не может быть пустой;
* `occurred_at` должен быть указан.

## REST API

| Метод    | Endpoint        | Назначение                  |
| -------- | --------------- | --------------------------- |
| `GET`    | `/`             | web-интерфейс               |
| `POST`   | `/items`        | создать запись              |
| `GET`    | `/items`        | получить список записей     |
| `GET`    | `/items/:id`    | получить запись по ID       |
| `PUT`    | `/items/:id`    | изменить запись             |
| `DELETE` | `/items/:id`    | удалить запись              |
| `GET`    | `/analytics`    | получить аналитику          |
| `GET`    | `/items/export` | экспортировать записи в CSV |

## Создание записи

```http
POST /items
Content-Type: application/json
```

Пример дохода:

```json
{
  "type": "income",
  "amount": 120000,
  "category": "salary",
  "description": "Зарплата",
  "occurred_at": "2026-08-01T12:00:00Z"
}
```

Пример расхода:

```json
{
  "type": "expense",
  "amount": 4500,
  "category": "food",
  "description": "Продукты",
  "occurred_at": "2026-08-02T18:30:00Z"
}
```

## Получение записи

```http
GET /items/1
```

## Изменение записи

```http
PUT /items/1
Content-Type: application/json
```

```json
{
  "type": "expense",
  "amount": 5000,
  "category": "food",
  "description": "Продукты и бытовые товары",
  "occurred_at": "2026-08-02T18:30:00Z"
}
```

## Удаление записи

```http
DELETE /items/1
```

## Получение списка

```http
GET /items
```

По умолчанию:

```text
limit = 50
offset = 0
sort_by = occurred_at
order = desc
```

## Фильтрация

Доступны query parameters:

| Параметр   | Назначение             |
| ---------- | ---------------------- |
| `from`     | начало периода         |
| `to`       | конец периода          |
| `type`     | `income` или `expense` |
| `category` | категория              |
| `sort_by`  | поле сортировки        |
| `order`    | `asc` или `desc`       |
| `limit`    | количество записей     |
| `offset`   | смещение               |

Пример:

```http
GET /items?type=expense&category=food&limit=20&offset=0
```

### Фильтрация по датам

Поддерживается формат RFC3339:

```text
2026-08-01T00:00:00Z
```

и сокращённый формат:

```text
2026-08-01
```

Например:

```http
GET /items?from=2026-08-01&to=2026-08-31
```

## Сортировка

Допустима сортировка по:

```text
occurred_at
amount
created_at
```

Например:

```http
GET /items?sort_by=amount&order=desc
```

или:

```http
GET /items?sort_by=created_at&order=asc
```

## Аналитика

Endpoint:

```http
GET /analytics
```

Возвращает агрегированную статистику:

```json
{
  "analytics": {
    "sum": 150000,
    "avg": 12500,
    "count": 12,
    "median": 7500,
    "p90": 30000
  }
}
```

### Метрики

`sum` — сумма значений.

`avg` — среднее значение.

`count` — количество операций.

`median` — медиана.

`p90` — 90-й процентиль.

Медиана и P90 рассчитываются непосредственно средствами PostgreSQL.

## Фильтрация аналитики

Для `/analytics` поддерживаются:

```text
from
to
type
category
```

Например, аналитика расходов:

```http
GET /analytics?type=expense
```

Расходы определённой категории:

```http
GET /analytics?type=expense&category=food
```

За определённый период:

```http
GET /analytics?from=2026-08-01&to=2026-08-31
```

## CSV-экспорт

Для выгрузки финансовых операций:

```http
GET /items/export
```

Можно применять те же фильтры:

```http
GET /items/export?type=expense&category=food
```

Ответ возвращается в формате:

```text
text/csv
```

с именем файла:

```text
items.csv
```

CSV содержит поля:

```text
id
type
amount
category
description
occurred_at
created_at
updated_at
```

## PostgreSQL

PostgreSQL используется для:

* постоянного хранения финансовых операций;
* CRUD-операций;
* фильтрации;
* сортировки;
* пагинации;
* агрегатных запросов;
* вычисления медианы;
* вычисления P90.

Для аналитики используются агрегатные функции PostgreSQL, включая:

```sql
SUM(amount)
AVG(amount)
COUNT(*)
PERCENTILE_CONT(0.5)
PERCENTILE_CONT(0.9)
```

## Структура проекта

```text
.
├── cmd
│   └── sales-tracker
│       └── main.go
│
├── config
│   └── docker.yaml
│
├── internal
│   ├── app
│   ├── config
│   ├── domain
│   ├── dto
│   ├── repository
│   │   └── postgres
│   ├── service
│   └── transport
│       └── http
│
├── migrations
├── web
├── Dockerfile
├── docker-compose.yml
├── Makefile
├── go.mod
└── go.sum
```

## Запуск

### Клонирование

```bash
git clone https://github.com/MarmulevSemyon/sales-tracker-service.git
cd sales-tracker-service
```

## Запуск через Docker Compose

Рекомендуемый вариант:

```bash
make docker-up
```

Перед запуском Docker Compose выполняются проверки проекта через Makefile.

После этого запускаются:

```text
PostgreSQL
Migration container
Sales Tracker Service
```

Migration container ожидает готовности PostgreSQL и применяет migrations перед запуском приложения.

Приложение будет доступно по адресу:

```text
http://localhost:8080
```

## Просмотр логов

```bash
make docker-logs
```

## Остановка

```bash
make docker-down
```

## Полный перезапуск окружения

```bash
make docker-restart
```

Команда выполняет:

```bash
docker compose down -v
docker compose up --build -d
```

> При `docker-restart` удаляется PostgreSQL volume, поэтому сохранённые данные будут потеряны.

## Локальный запуск

```bash
make run
```

Команда запускает:

```bash
go run ./cmd/sales-tracker
```

Для локального запуска необходимо самостоятельно обеспечить доступ к PostgreSQL и корректной конфигурации приложения.

## Сборка

```bash
make build
```

Перед сборкой автоматически запускается цепочка проверок:

```text
fmt → vet → lint → build
```

Бинарный файл создаётся в:

```text
bin/sales-tracker
```

## Проверка качества кода

### Форматирование

```bash
make fmt
```

Запускается:

```bash
gofmt -w ./cmd ./internal
```

### Go Vet

```bash
make vet
```

Перед `go vet` автоматически выполняется форматирование.

### Линтер

```bash
make lint
```

Цепочка:

```text
fmt
 ↓
vet
 ↓
golint
```

Для линтинга используется `golint`.

Если он не установлен:

```bash
go install golang.org/x/lint/golint@latest
```

## Основные команды Makefile

| Команда               | Назначение                              |
| --------------------- | --------------------------------------- |
| `make run`            | запустить приложение локально           |
| `make build`          | выполнить проверки и собрать приложение |
| `make fmt`            | форматировать Go-код                    |
| `make vet`            | форматирование + `go vet`               |
| `make lint`           | форматирование + `go vet` + `golint`    |
| `make docker-up`      | проверки + запуск Docker Compose        |
| `make docker-down`    | остановить Docker Compose               |
| `make docker-logs`    | вывести логи контейнеров                |
| `make docker-restart` | пересоздать Docker-окружение и volume   |
| `make clean`          | удалить собранные бинарные файлы        |

## Очистка

```bash
make clean
```

Удаляет директорию:

```text
bin/
```

## Использованные технологии

* **Go**
* **PostgreSQL**
* **REST API**
* **SQL**
* **HTTP**
* **JSON**
* **CSV**
* **Docker**
* **Docker Compose**
* **Database migrations**
* **Makefile**
* **WB Framework**

## Демонстрируемые навыки

### Backend-разработка на Go

Организация backend-приложения с разделением ответственности между HTTP transport, service, repository, DTO и domain layers.

### REST API

Реализация CRUD API с:

* JSON request/response;
* URL parameters;
* query parameters;
* корректными HTTP status codes;
* обработкой ошибок.

### PostgreSQL

Работа с PostgreSQL:

* INSERT;
* SELECT;
* UPDATE;
* DELETE;
* параметризованные SQL-запросы;
* фильтрация;
* сортировка;
* пагинация;
* агрегатные вычисления.

### SQL Analytics

Выполнение аналитических вычислений непосредственно средствами PostgreSQL:

* сумма;
* среднее;
* количество;
* медиана;
* 90-й процентиль.

### Фильтрация

Построение API для фильтрации данных по:

* временному интервалу;
* типу операции;
* категории.

### Сортировка

Безопасное формирование динамического `ORDER BY` через ограниченный набор разрешённых полей и направлений сортировки.

### Пагинация

Использование:

```sql
LIMIT
OFFSET
```

для постраничного получения данных.

### Валидация

Валидация бизнес-данных в service layer:

* допустимые типы операций;
* неотрицательная сумма;
* обязательная категория;
* обязательная дата операции.

### CSV

Формирование и передача CSV-файла через HTTP.

### Layered Architecture

Разделение приложения на:

```text
domain
dto
repository
service
transport
```

### Docker

Контейнеризация Go-приложения.

### Docker Compose

Оркестрация:

* приложения;
* PostgreSQL;
* отдельного контейнера migrations.

### Makefile

Автоматизация:

* форматирования;
* статического анализа;
* линтинга;
* сборки;
* локального запуска;
* управления Docker Compose.

## История проекта

Проект разработан в рамках программы подготовки Go-разработчиков **WB Tech**.

Основная цель проекта — практическая работа с REST API, PostgreSQL, SQL-аналитикой, фильтрацией, пагинацией, CSV-экспортом и слоистой архитектурой backend-приложения.
