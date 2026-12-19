# Непрерывная интеграция

> Сверено с [master `01534b6`](https://github.com/bountymk/studhub/tree/01534b60bb4a6a7fe6333b4af7dafda4bac14744).

GitHub Actions запускает `.github/workflows/ci.yml` при push, pull_request и ручном workflow_dispatch.

| Job | Проверки |
|---|---|
| Compose smoke test | Сборка и запуск Compose с временной БД и тестовыми переменными, проверки доступности backend и прокси frontend |
| Security scans | Gitleaks — история Git; pip-audit — backend-зависимости; Bandit — Python; Trivy — backend Dockerfile и образ (HIGH/CRITICAL завершают проверку ошибкой) |
| Backend tests | Python, временная PostgreSQL 18, схема и справочник, pytest; живой Supabase исключён |
| Frontend lint and build | npm ci, ESLint, TypeScript/Vite build |

Отдельный ML workflow запускает Ruff lint/format, проверку экспорта схем, pytest и проверку JSON-сериализации Celery на Python 3.10/3.12. Проверки CI не подтверждают автоматически доступность внешнего провайдера, реальную нагрузку или отсутствие всех уязвимостей. Результаты конкретного коммита смотрят на [Actions](https://github.com/bountymk/studhub/actions). [Методы тестирования](Методы-тестирования).
