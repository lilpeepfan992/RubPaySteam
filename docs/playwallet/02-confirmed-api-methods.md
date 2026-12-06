# Список подтверждённых API-методов PlayWallet B2B

Дата обращения к источникам: **7 декабря 2026**. Все факты — только из официальных открытых источников PlayWallet. Полные примеры запросов и ответов — в [01-technical-report.md](01-technical-report.md) (раздел 5).

Обозначения источников:

- **[S1]** https://playwallet.bot/api — официальная страница «Steam Top-up API» (обновлена 28.11.2026)
- **[S2]** https://docs.playwallet.bot/ru/api — официальная документация
- **[S5]** https://steam-rates.playwallet.bot/latest-rate/ — живая проверка 07.12.2026

## Сводная таблица методов

| HTTP-метод | Endpoint | Назначение | Ключевые параметры | Источник |
|---|---|---|---|---|
| GET | `/get-balance` | баланс, замороженный баланс, комиссия, каталог услуг | заголовок `pw-api-key` | [S1], [S2] |
| POST | `/create-order/` | создание заказа на пополнение | `externalId`, `serviceId`, `amount`, `login` (тело) | [S1], [S2] |
| POST | `/pay-order/` | оплата созданного заказа | `id`, `externalId`, `token = SHA-512(id + createdDateTime)` | [S1], [S2] |
| GET | `/get-order/{id}` | статус заказа по идентификатору | `id` в пути | [S1], [S2] |
| GET | `/get-order-list/` | история заказов с пагинацией | `offset` (0), `limit` (10) | [S1], [S2] |
| GET | `/latest-rate/` | последний курс пары | `currency_code`, `base_currency_code` (необязательны) | [S1], [S5] |
| GET | `/rates/` | курсы пары за период | + `start_date`, `end_date` (YYYY-MM-DD) | [S1] |

Методы Merchant API выполняются относительно base URL (см. ниже) и требуют заголовок `pw-api-key` и белый список IP-адресов мерчанта. Методы Steam Rates API публичны и не требуют авторизации.

## Подтверждённые константы

| Константа | Значение | Источник |
|---|---|---|
| Статусы заказов | `active` / `queued` / `completed` / `error` | [S1], [S2] |
| Минимальный заказ | 0,25 $; верхнего предела нет (FAQ), но у каждой услуги есть `minAmount` / `maxAmount` | [S1] |
| Комиссия | 2 % на старте; 1 % при обороте > 5 000 $/мес; 0,5 % при обороте > 50 000 $/мес | [S1], [S2] |
| Валюта баланса и заказов | USD | [S1] |
| Страны Steam | 12 стран (RU, AZ, AM, BY, KZ, KG, MD, TJ, TM, UZ, GE, UA) | [S1], [S2] |
| PAY-токен | SHA-512 от конкатенации `id + createdDateTime`, hex | [S1], [S2] |
| DEV-среда | бесплатна; заказ на 1 $ — успех, иная сумма — ошибка; DEV-логин `123456789` | [S1], [S2] |
| Авторизация | заголовок `pw-api-key` + белый список IP | [S1] |

## Base URL

| Контур | Среда | Base URL | Источник |
|---|---|---|---|
| Merchant API | PROD | `https://merchant.playwallet.bot/api/merchant/` | [S1] |
| Merchant API | DEV | `https://dev-merchant.playwallet.bot/api/merchant` | [S1] |
| Merchant API | DEV (вариант) | `https://dev.merchant.playwallet.bot/api/merchant/` | [S2] |
| Steam Rates API | публичный | `https://steam-rates.playwallet.bot/` | [S1] |

Для DEV-среды официальные источники дают два разных адреса — актуальный вынесен в [вопросы поддержке](07-questions-for-support.md).
