# API Automation Project (Junior QA)

Фреймворк для автоматизации тестирования API (API Challenges).

## Стек
- JavaScript / Node.js
- Playwright
- Allure

## Архитектура
- **Builder** (`src/builders/todo.builder.js`) — генерация тестовых данных.
- **Facade** (`src/facades/todo.facade.js`) — инкапсуляция бизнес-сценариев.
- **Controller** (`src/controllers/todo.controller.js`) — выполнение HTTP-запросов.
- **Fixtures** (`src/fixtures/api.fixture.js`) — внедрение зависимостей.

## Запуск
1. Установить зависимости: `npm install`
2. Запустить тесты: `npx playwright test`
3. Сгенерировать отчет: `npx allure generate allure-results --clean -o allure-report`

## Покрытие
- 31 тест (GET, POST, PUT, PATCH, DELETE)
- Валидация статус-кодов и бизнес-логики.
- Теги: `@get`, `@post`, `@put`, `@patch`, `@delete`.
