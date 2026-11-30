# Перезапуск CRM

Кнопка **«Перезапустить CRM»** в шапке чата умника перезапускает только процесс сайта, чтобы подхватить правки Python и `urls.py` с тома репозитория. Postgres, Redis, контейнер `telegram_bot`, Caddy и процесс умника эта кнопка не останавливает.

Ручная команда `docker compose restart app` — это ровно вызов умника. Образ она не пересобирает и переменные из `.env` заново не читает. Запасной путь кнопки тоже поднимает контейнер заново, но SIGTERM процесса 1, без Docker CLI.

## Кто может нажать

Владелец системы: активный пользователь с ролью `superadmin` **или** с флагом Django `is_superuser`. Это `accounts.permissions.is_platform_owner`.

Роль `admin`, роль `head` и логин `admin` без этого флага кнопку не видят. `POST /settings/restart-crm/` для них отвечает `403` и телом `{"ok": false, "error": "forbidden"}`. Запись в аудит при отказе не создаётся.

`ensure_superadmin` (она есть в команде старта сервиса `app`) создаёт или обновляет учётку с логином `superadmin`, ролью `superadmin` и `is_superuser=True`. Переменную `PLATFORM_OWNER_USERNAME` эта команда не читает. Пароль она меняет только с флагом `--reset-password`.

## Где кнопка

Виджет чата подключён в `templates/base.html` для вошедшего сотрудника. Кнопка рисуется только если `can_restart_crm` (тот же `is_platform_owner`).

На `/app/` виджет скрыт: `show_umnik_chat` ложен, когда путь начинается с `/app/`. В PWA кнопки нет. В десктопных «Комнатах» (`/rooms/`, обычный `base.html`) она есть у владельца.

Клик спрашивает подтверждение: сайт на несколько секунд недоступен, базу и умника не трогаем. Дальше браузер шлёт `POST` с сессией и `X-CSRFToken`.

| Метод и путь | Кто | Что делает |
|---|---|---|
| `POST /settings/restart-crm/` | сессия владельца | аудит, затем перезапуск |
| `POST {UMNIK_URL}/crm/ops/restart-app` | CRM → умник на хосте | `docker compose restart app` |
| MCP-инструмент `restart_crm` | чат владельца через Claude | тот же `docker compose restart app`, без кнопки |

`GET` на `/settings/restart-crm/` не принят (`require_POST`).

## Два пути кнопки

`system_settings.views.restart_crm` сначала пишет `AuditEvent`, потом пробует умника. Запасной путь включается на **любой** неуспешный ответ умника, не только когда процесс умника лежит.

### 1. Через умника на хосте

`deals.services.umnik.request_umnik_restart` делает `POST {UMNIK_URL}/crm/ops/restart-app` с телом `{"actor": "<логин>"}`, заголовками `Authorization: Bearer <UMNIK_TOKEN>` (если токен задан) и `X-Umnik-Actor`. Ждёт не дольше **30 секунд**.

Пустой `UMNIK_URL` сразу даёт `not_configured`, HTTP-ошибка — `http_<код>`, обрыв, таймаут или не-JSON — `unreachable`, JSON не-объект — `bad_payload`.

На стороне умника (`umnik/crm_api.py`, `restart_app_http`) запрос проходит `GuardMiddleware` всего HTTP-сервера:

- адрес не из частной сети — `403` «Только локальная сеть» (мост Docker частный, публичный IP нет);
- если задан `MCP_TOKEN` и клиент не loopback, нужен `Authorization: Bearer <MCP_TOKEN>`, иначе `401`.

Дальше `confirm_owner_via_crm`: `GET {CRM_API_URL}/api/umnik/me/` с тем же Bearer и `X-Umnik-Actor`. Django (`deals.umnik_api.umnik_me`) пускает только активного пользователя и отдаёт `umnik_capabilities`. Владелец там с `can_restart_crm` и `can_edit_code`. Если этот вызов не удался, умник пускает перезапуск только когда логин актора равен `PLATFORM_OWNER_USERNAME` (по умолчанию `superadmin`).

Сама команда — `umnik/ops.py`, `restart_crm_app`:

```text
docker compose -f <CRM_ROOT>/docker-compose.yml restart app
```

Каталог — `CRM_ROOT` (на VPS обычно `/home/admin/ch-crm`). Таймаут команды **120 секунд**. Успех: `{"ok": true, "via": "compose", "answer": "Перезапускаю контейнер CRM (app). База и умник не тронуты."}`. Нет файла compose — `no_compose`, нет бинарника `docker` — `no_docker`, ненулевой код или таймаут — `restart_failed` (текст stderr обрезается до 800 символов).

Пользователь сервиса умника (`admin` в `umnik/deploy/ch-crm-umnik.service`) должен быть в группе `docker`. Иначе compose не выполнится.

`docker compose restart` не пересоздаёт контейнер. Код с тома `.:/app` новый процесс прочитает. Значения `.env`, которые Compose подставил при создании контейнера, останутся старыми: Django читает только `os.environ`, файл `.env` сам не открывает. Новые переменные — `docker compose up -d --force-recreate app`.

Пока идёт `restart app`, Daphne внутри этого же контейнера получает SIGTERM. Запрос кнопки обрывается **до** того, как Django получит JSON от умника. Браузер показывает «Запрос на перезапуск не дошёл.» Это ожидаемо при живом умнике и рабочем Docker: сайт поднимается заново, страницу обновляют вручную, когда она снова отвечает. Автообновление через 4 секунды срабатывает только если JSON успел вернуться.

### 2. Запасной SIGTERM внутри контейнера

Если ответ умника не `ok`, а в корне файловой системы есть `/.dockerenv`, `schedule_self_restart` через **1,5 с** шлёт `SIGTERM` процессу 1 и сразу возвращает:

```json
{"ok": true, "via": "self", "answer": "Умник не ответил — перезапускаю процесс CRM в контейнере."}
```

В `docker-compose.yml` у `app` стоит `restart: unless-stopped`, а команда сервиса заканчивается на `exec daphne`. После `exec` процесс 1 — это Daphne, контейнер выходит, Docker поднимает его снова. Перед Daphne команда каждый раз выполняет `migrate --noinput`, `ensure_superadmin` и `collectstatic --noinput`.

Образ `Dockerfile` не задаёт `ENTRYPOINT`. Файл `docker/entrypoint.sh` этот сервис не вызывает (там в конце `runserver`, и он смотрит на флаги `DJANGO_RUN_*`, которые команда Compose игнорирует).

Вне контейнера запасного пути нет: `not_in_docker`. Кнопка тогда не убивает локальный `runserver`. Если умник при этом тоже не смог сделать `restart app`, ответ `503` и текст «Не удалось перезапустить CRM. Проверьте умник на хосте или Docker.»

Запасной путь не проверяет права второй раз. Он доступен только запросу, который уже прошёл `is_platform_owner`. Поэтому `401`/`403` умника (чужой `UMNIK_TOKEN` и `MCP_TOKEN`, whoami не дошёл, логин суперпользователя не совпал с `PLATFORM_OWNER_USERNAME`) внутри контейнера всё равно заканчиваются SIGTERM.

Если `docker compose restart` длится дольше 30 секунд, CRM считает умника недоступным и планирует второй SIGTERM через 1,5 с, пока первый перезапуск ещё идёт.

## Чат, не кнопка

Владелец может попросить умника перезапустить CRM текстом. `resolve_edit_code` включает режим правки кода: сразу, если логин равен `PLATFORM_OWNER_USERNAME`, иначе по `confirm_owner_via_crm`. В промпт владельца (`CRM_CHAT_PROMPT_OWNER`) входит вызов `restart_crm` после правок Python. Инструмент есть в списке Claude только при `edit_code`. Сотрудник без этого права получает отказ «Код и Docker нельзя».

Инструмент идёт через stdio-MCP (`MCP_CRM_MODE=1`, `MCP_EDIT_CODE=1`), снова вызывает `restart_crm_app` и **не** заходит в `POST /settings/restart-crm/`. Строки `crm.restart_requested` от чата нет, запасного SIGTERM тоже нет. Если Docker не сработал, в чат возвращается текст ошибки, процесс CRM остаётся.

`guard_write` / `guard_crm` режут инструмент вне чата CRM и при `MCP_FORCE_READONLY` или сетевом клиенте с `LAN_READONLY` (по умолчанию включён).

## Журнал

Кнопка до вызова умника пишет `accounts.AuditEvent`:

| Поле | Значение |
|---|---|
| `event_type` | `crm.restart_requested` |
| `entity_model` | `system` |
| `payload` | `{"username": "<логин>"}` |
| `actor` | текущий пользователь |

Строка коммитится сразу (автокоммит Django) и переживает перезапуск. Типа нет в `FEED_EVENT_TYPES`, на главной в ленте её нет. Модель не зарегистрирована в Django admin. Уведомление и websocket не шлются. Если запись в БД упала, до умника запрос не доходит.

Неуспешный перезапуск отдельным событием не отмечается: строка уже есть, даже если оба пути вернули ошибку.

## Что перезапуск не делает

- Не пересобирает образ. Новый пакет из `requirements.txt` или правка `Dockerfile` — `docker compose build app`, затем `docker compose up -d app`. Уже запущенный `telegram_bot` при этом остаётся на старом образе, пока его сервис не пересоздадут.
- Не читает свежий `.env`. Нужен `--force-recreate`.
- Не трогает `db`, `redis`, `telegram_bot`, `caddy` и systemd-юнит умника.
- Не подхватывает шаблон сам по себе: шаблон читается на запрос, хватает обновления страницы. Python и `urls.py` без нового процесса не видны.
- Не сбрасывает пароль владельца.

После старта сайт молчит, пока не закончатся migrate, ensure_superadmin и collectstatic. Четыре секунды в браузере могут попасть в это окно.

## Если кнопка «не сработала»

| Что видно | Куда смотреть |
|---|---|
| Кнопки нет | Роль не `superadmin` и нет `is_superuser`, пользователь неактивен, или открыт `/app/` |
| `403` `forbidden` | Сессия есть, владелец — нет. Логин `admin` сам по себе не владелец |
| «Запрос на перезапуск не дошёл.», сайт через короткое время снова открывается | Умник успел сделать `restart app` и убил текущий Daphne. Обновить страницу |
| В чате «Умник не ответил — перезапускаю процесс CRM в контейнере.» | Умник не вернул `ok`. Контейнер гасится SIGTERM. Проверить `UMNIK_URL`, токен и `docker compose ps` |
| `503`, процесс жив | Не Docker (`нет /.dockerenv`) и умник не выполнил compose. Либо оба пути отказали |
| `restart_failed` / пустой ответ compose | Пользователь `admin` не в группе `docker`, нет сокета, неверный `CRM_ROOT` |
| Сайт поднялся со старыми настройками | Меняли `.env`, а контейнер только `restart`, не пересоздавали |
| Сайт поднялся со старым кодом зависимостей | Меняли `requirements.txt`, образ не собирали |
| Чат обещал перезапуск, контейнер на месте | Инструмент `restart_crm` не вызывался или Docker вернул ошибку. Запасного SIGTERM у чата нет |

Проверка на сервере:

```bash
docker compose ps app
docker compose logs app --tail=80
```

Группа Docker и `CRM_ROOT` задаются для умника, не для контейнера CRM. См. [umnik/SETUP_QUERY.md](../umnik/SETUP_QUERY.md).

## Код

| Файл | Роль |
|---|---|
| `templates/includes/umnik_chat.html` | кнопка `#umnik-restart-crm`, подтверждение, `POST`, перезагрузка через 4 с |
| `core/context_processors.py` | флаг `can_restart_crm` |
| `system_settings/views.py` `restart_crm` | сессия, аудит, выбор пути |
| `system_settings/urls.py` | `settings/restart-crm/` |
| `deals/services/umnik.py` | `request_umnik_restart`, `schedule_self_restart` |
| `umnik/crm_api.py` | `POST /crm/ops/restart-app`, промпт владельца |
| `umnik/ops.py` | проверка владельца и `docker compose restart app` |
| `umnik/mcp_server.py` | инструмент `restart_crm` |
| `umnik/mcp_guard.py` | сеть, Bearer, запрет записи не из чата CRM |
| `docker-compose.yml` | сервис `app`: migrate, ensure_superadmin, collectstatic, `exec daphne`, `restart: unless-stopped` |
| `system_settings/tests.py` | роль `admin` и логин `admin` получают 403; `superadmin` видит кнопку |
