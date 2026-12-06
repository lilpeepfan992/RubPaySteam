# RubPaySteam

**RubPay** — демонстрационный сервис пополнения Steam: веб-сайт (React + Vite + Tailwind CSS), Telegram-бот (Python, aiogram 3), единая серверная часть (Python, FastAPI) и SQLite.

Проект учебный: реальные платежи и заказы поставщику не отправляются, разработка ведётся на MockProvider (полная имитация поставщика).

## Статус

- Этап: исследование поставщика и проектирование интеграции (код интеграции ещё не написан).
- Поставщик: PlayWallet B2B (https://b2b.playwallet.bot/). Открытая документация изучена по официальным источникам, см. `docs/playwallet/`.

## Документация

| Файл | Содержание |
|---|---|
| [01-technical-report.md](docs/playwallet/01-technical-report.md) | Полный технический отчёт по API PlayWallet B2B |
| [02-confirmed-api-methods.md](docs/playwallet/02-confirmed-api-methods.md) | Список подтверждённых API-методов |
| [03-unconfirmed-capabilities.md](docs/playwallet/03-unconfirmed-capabilities.md) | Неизвестные и неподтверждённые возможности |
| [04-integration-architecture.md](docs/playwallet/04-integration-architecture.md) | Архитектура интеграции PlayWallet с RubPay |
| [05-python-file-structure.md](docs/playwallet/05-python-file-structure.md) | Предлагаемая структура файлов Python |
| [06-development-plan.md](docs/playwallet/06-development-plan.md) | План последовательной разработки |
| [07-questions-for-support.md](docs/playwallet/07-questions-for-support.md) | Вопросы в поддержку PlayWallet |

## Принципы проекта (безопасность)

- API-ключи поставщика — только в переменных окружения бэкенда; в frontend и в git секретов нет.
- Пароли Steam не запрашиваются и не хранятся: API поставщику нужен только логин аккаунта.
- Логи запросов к поставщику — без секретных данных (санитайзер маскирует key/token/secret/password/sign).
- Реальные заказы отключены: `PLAYWALLET_PROVIDER=mock` по умолчанию; первым подключается DEV-ключ PlayWallet.
- Входящие webhook-уведомления не принимаются, пока механизм их подписи не подтверждён поддержкой поставщика.
