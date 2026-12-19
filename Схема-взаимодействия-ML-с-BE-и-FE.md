# Взаимодействие ML с BE и FE

> Сверено с [master `01534b6`](https://github.com/bountymk/studhub/tree/01534b60bb4a6a7fe6333b4af7dafda4bac14744).

```mermaid
sequenceDiagram
    participant FE as Интерфейс
    participant BE as Backend
    participant DB as PostgreSQL
    participant W as background-worker
    participant ML as ML API
    participant LLM as Провайдер
    FE->>BE: POST summary/jobs + JWT
    BE->>DB: Проверка доступа, запись queued
    BE-->>FE: 202 + job id
    W->>DB: Захват задачи, running
    W->>ML: Доступные файлы и параметры
    ML->>ML: Извлечение текста, OCR при необходимости
    ML->>LLM: Текст и запрос
    LLM-->>ML: Структурированный результат
    ML-->>W: Проверенный результат или ошибка
    W->>DB: Сохранение выжимки, succeeded/failed
    loop Опрос каждые 1,5 сек
        FE->>BE: GET jobs/id
        BE-->>FE: Статус
    end
    FE->>BE: GET jobs/id/result
    BE-->>FE: Результат или ошибка
```

ML API доступен только во внутренней сети корневого Compose. JWT и ключ Supabase не передаются провайдеру. Вызовы генерации тестов и экспорта PDF из текущего интерфейса синхронные, но backend предоставляет и фоновые варианты. Генерация может завершиться ошибкой валидации, доступа, парсинга, OCR, ограничения или провайдера; интерфейс показывает сообщение. Уведомления отображают итог запроса и не управляют вычислением ML.

Отдельный локальный `material-structure-worker` формирует индекс предпросмотра без LLM. [Архитектура](Архитектура) · [Swagger и OpenAPI](Swagger-и-OpenAPI).

## Иллюстрации ранее подготовленных макетов

Снимки служат визуальными референсами. Поведение актуальной реализации описано выше.

![img_01.png](images/shema_vzaimodeystviya_ml_s_be_i_fe/img_01.png)
