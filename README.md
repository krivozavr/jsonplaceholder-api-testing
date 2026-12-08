# JSONPlaceholder — REST API Testing

## О проекте

Учебный проект по ручному и автоматизированному тестированию REST API с использованием Postman.

Цель проекта — получить практический опыт тестирования API, проверки HTTP-методов, структуры ответов, обработки некорректных данных, фильтрации, сортировки и пагинации.

**API:** https://jsonplaceholder.typicode.com

**Инструменты:**
- Postman
- JavaScript (Postman Tests)
- Git / GitHub

## Область тестирования

**Тестируемые ресурсы и функциональность:**
- Posts
- Query Parameters и фильтрация
- Сортировка
- Пагинация
- CRUD-операции

**HTTP-методы:**
- GET
- POST
- PUT
- PATCH
- DELETE

**Виды и техники тестирования:**
- Positive Testing
- Negative Testing
- Functional Testing
- Boundary Value Analysis
- Проверка структуры Response Body
- Проверка типов данных

## Покрытие тестами

- **21** тестовый сценарий
- **69** автоматизированных проверок
- **69 Passed**
- **0 Failed**

### Автоматизированные проверки

- HTTP Status Code
- Структура Response Body
- Наличие обязательных полей
- Типы и значения данных
- Результаты фильтрации
- Порядок сортировки
- Количество записей при пагинации
- Content-Type
- Обработка пустых и некорректных входных данных

## Структура проекта

- `test-cases/` — тестовые сценарии и результаты тестирования
- `JSONPlaceholder API Testing.postman_collection.json` — Postman Collection с запросами и автоматизированными проверками
- `JSONPlaceholder Environment.postman_environment.json` — конфигурация Postman Environment

## Запуск тестов

1. Скачайте Postman Collection из репозитория и импортируйте её в Postman.
2. Импортируйте Postman Environment.
3. Выберите `JSONPlaceholder Environment`.
4. Откройте Collection Runner.
5. Запустите коллекцию в режиме Functional.

## Результаты тестирования

Коллекция была запущена локально с использованием Postman Collection Runner.

| Показатель | Результат |
|---|---:|
| Всего автоматизированных проверок | 69 |
| Passed | 69 |
| Failed | 0 |

## Важные замечания

JSONPlaceholder — тестовый Fake REST API, предназначенный для обучения, тестирования и прототипирования.

Операции POST, PUT, PATCH и DELETE имитируют изменение ресурсов, но не сохраняют изменения в постоянной базе данных.

Зафиксированное поведение API относится к JSONPlaceholder и не является универсальным стандартом обработки входных данных для всех REST API.

## Статус проекта

Завершён первый этап: ручное тестирование, автоматизация проверок в Postman и документирование результатов.
