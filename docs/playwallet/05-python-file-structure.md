# Предлагаемая структура файлов Python (RubPay)

Структура отражает принцип «единый Backend API для сайта и Telegram-бота»: FastAPI-приложение содержит и HTTP-роутеры, и модуль aiogram, а провайдеры изолированы в отдельном пакете. Структура минимальна для демонстрационной версии (SQLite) и расширяется без перестроения: смена БД на PostgreSQL затрагивает только `db/base.py`, добавление нового поставщика — только пакет `providers`.

## Дерево репозитория

```text
rubpay/
+-- backend/
|   +-- app/
|   |   +-- main.py                  # FastAPI: роутеры, lifespan, воркер
|   |   +-- config.py                # Settings (pydantic-settings, .env)
|   |   +-- db/
|   |   |   +-- base.py              # async engine + session (aiosqlite)
|   |   |   +-- models.py            # Order, ProviderRequest
|   |   +-- schemas/
|   |   |   +-- orders.py            # Pydantic-схемы запросов/ответов API
|   |   +-- services/
|   |   |   +-- orders.py            # бизнес-логика заказов (без провайдера)
|   |   +-- providers/
|   |   |   +-- base.py              # BaseProvider ABC + DTO (ServiceInfo...)
|   |   |   +-- mock.py              # MockProvider: полный цикл статусов
|   |   |   +-- playwallet/
|   |   |       +-- client.py        # httpx: base URL, заголовок, таймауты
|   |   |       +-- provider.py      # PlayWalletProvider(BaseProvider)
|   |   |       +-- schemas.py       # модели ответов PlayWallet
|   |   |       +-- token.py         # SHA-512(id + createdDateTime)
|   |   |       +-- exceptions.py    # PWAuthError, PWValidationError...
|   |   +-- api/
|   |   |   +-- deps.py              # DI: сессия БД, активный провайдер
|   |   |   +-- routes_orders.py     # POST /orders, GET /orders/{id}
|   |   |   +-- routes_webhook.py    # /webhooks/playwallet (выключен)
|   |   +-- bot/
|   |   |   +-- main.py              # aiogram 3: polling, тот же OrdersService
|   |   |   +-- handlers/
|   |   |       +-- orders.py        # сцены пополнения Steam
|   |   +-- security/
|   |   |   +-- logging.py           # sanitizer: маскирование key/token/...
|   |   +-- worker.py                # поллинг статусов + reconciliation
|   +-- tests/
|   |   +-- test_mock_provider.py
|   |   +-- test_orders_idempotency.py
|   |   +-- test_logging_sanitizer.py
|   +-- .env.example                 # фиктивные значения, без ключей
|   +-- pyproject.toml
+-- frontend/                        # React + Vite + Tailwind
+-- docs/                            # документация (эта папка)
```

## Назначение ключевых файлов backend

| Файл | Ответственность |
|---|---|
| `app/config.py` | чтение .env: `PLAYWALLET_PROVIDER`, `PLAYWALLET_BASE_URL`, `PLAYWALLET_API_KEY`, `PLAYWALLET_WEBHOOK_ENABLED`, `BOT_TOKEN`, `DATABASE_URL` |
| `app/providers/base.py` | ABC BaseProvider, DTO ProviderOrder / ServiceInfo / WebhookResult, маппинг статусов |
| `app/providers/mock.py` | имитация поставщика: каталог услуг, переход статусов по таймеру, сценарии ошибок, DEV-логика «1 $ — успех» |
| `app/providers/playwallet/client.py` | httpx.AsyncClient, заголовок `pw-api-key`, таймауты, ретраи GET, сборка pay-токена |
| `app/services/orders.py` | создание/статусы заказов RubPay, идемпотентность по external_id, вызовы провайдера, уведомления |
| `app/api/routes_orders.py` | REST-эндпоинты для сайта и админ-панели; бот использует те же сервисы напрямую |
| `app/api/routes_webhook.py` | отключённый webhook-контур (404 при выключенном флаге) |
| `app/worker.py` | фоновый опрос статусов в промежуточных состояниях + периодическая сверка list_orders |
| `app/security/logging.py` | санитайзер логов и запись provider_requests |

## .env.example (фиктивные значения)

```text
# Режим провайдера: mock (по умолчанию) | playwallet
PLAYWALLET_PROVIDER=mock
# Базовый URL Merchant API (DEV/PROD уточняется у поддержки)
PLAYWALLET_BASE_URL=https://merchant.playwallet.bot/api/merchant/
# Ключ мерчанта: только здесь, никогда в коде и логах
PLAYWALLET_API_KEY=replace-me-in-local-env
# Webhook-контур: выключен, пока механизм не подтверждён
PLAYWALLET_WEBHOOK_ENABLED=false
BOT_TOKEN=replace-me-in-local-env
DATABASE_URL=sqlite+aiosqlite:///./rubpay.db
```

Ключевые зависимости backend: `fastapi`, `uvicorn`, `sqlalchemy[asyncio]`, `aiosqlite`, `httpx`, `aiogram`, `pydantic-settings`, `pytest`, `ruff`.
