# Схема взаимодействия ML с BE и FE

Frontend StudyHub работает на React и TypeScript. Nginx отправляет запросы с префиксом `/backend/` в FastAPI Backend. Backend проверяет сессию Supabase и права на материалы. ML API доступен внутри Docker Compose по адресу `http://ml-api:8001`.

```mermaid
flowchart LR
    FE["React + TypeScript"] --> NX["Nginx /backend/"]
    NX --> BE["Backend / FastAPI"]
    BE --> AUTH["Supabase Auth"]
    BE --> DB["PostgreSQL 18"]
    DB --> W["Фоновый обработчик Backend"]
    W --> DB
    BE --> FILES["Том загруженных материалов"]
    W --> FILES
    W --> ML["ML API / FastAPI"]
    BE --> ML
    ML --> LLM["DeepSeek через OpenAI-совместимый API"]
```

## Выжимки

1. FE вызывает `POST /api/v1/spaces/{space_id}/summary/jobs`. Backend проверяет доступ, фиксирует набор источников и возвращает `202` с идентификатором задачи.
2. Обработчик забирает задачу из PostgreSQL, повторно проверяет права и отправляет файлы, их идентификаторы и параметры в `POST /v1/spaces/{space_id}/summary` сервиса ML. Пользовательский JWT остаётся в Backend.
3. ML извлекает текст, при необходимости распознаёт сканы, обрабатывает текст по частям и собирает структурированную выжимку. Backend валидирует результат и связывает его с использованными материалами.
4. FE опрашивает `GET /api/v1/jobs/{job_id}`, затем запрашивает `GET /api/v1/jobs/{job_id}/result` либо показывает сообщение об ошибке. Экспорт сохранённой выжимки в PDF выполняет Backend.

Страницы и разделы для предпросмотра подготавливает отдельный `material-structure-worker`. Он читает сохранённые материалы и обновляет их структуру в PostgreSQL.

## Тесты

Интерфейс вызывает `POST /api/v1/spaces/{space_id}/tests/generate`. Backend передаёт выбранные файлы и параметры генерации в `POST /v1/tests/generate/batch` и сохраняет проверенный результат. Фоновая альтернатива доступна через Backend endpoint `POST /api/v1/spaces/{space_id}/tests/jobs`.

После сдачи теста Backend сверяет ответы с сохранённым тестом. `POST /v1/tests/review` формирует разбор по контракту без дополнительного обращения к языковой модели.

[Фоновые задачи](https://github.com/bountymk/studhub/blob/master/backend/docs/background-jobs.md) · [Конфигурация Docker Compose](https://github.com/bountymk/studhub/blob/master/docker-compose.yml)
