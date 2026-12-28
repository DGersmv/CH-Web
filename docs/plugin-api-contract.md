# Импорт версии из плагина ArchiCAD

Контракт `POST /api/plugin/project-versions/`. Источник правды — `deals/api_views.py` (`PluginProjectVersionCreateApi`). Версия контракта в сохранённом JSON: `v0-draft`.

Плагин присылает код проекта, число модулей и список объектов с `guid`. CRM создаёт новую `ProjectVersion` с `source=archicad`. Цену по объектам сервер не считает, PDF в этом запросе не принимает.

## Куда слать

| | |
|---|---|
| Метод | `POST` |
| URL | `/api/plugin/project-versions/` |
| Тело | JSON-объект, `Content-Type: application/json` |
| Успех | `201` |
| Код в UI настроек | `/settings/integrations/` показывает абсолютный URL этого endpoint |

Локально это `http://localhost:8001/api/plugin/project-versions/`. На проде — тот же путь на публичном адресе CRM.

`GET` с валидным токеном отвечает `405`. Без токена любой метод отвечает `403`.

## Токен

Рабочий ключ — `IntegrationToken` из `/settings/integrations/`. Страницу открывают роли `head`, `admin` и `superadmin`. Ключ показывается один раз при создании. В таблице остаётся маска. Кнопка «Удалить» стирает строку. Поле `is_active` есть в модели и в Django admin; выключенный ключ endpoint не принимает.

Заголовок:

```http
Authorization: Bearer <ключ>
```

или

```http
Authorization: Token <ключ>
```

Регистр слова `Bearer` / `Token` не важен. Проверка: ключ есть в `IntegrationToken`, `is_active=True`, владелец `is_active=True`. После успеха обновляется `last_used_at`. Запрос выполняется от имени владельца токена: он пишется в `ProjectVersion.created_by`, `ProjectFile.uploaded_by` и `AuditEvent.actor`.

Список владельцев на форме — активные сотрудники без роли `superadmin` (`staff_users_qs`). Роль владельца токена endpoint не проверяет: проектировщик с валидным ключом создаёт версию так же, как руководитель.

Что этот endpoint не принимает:

- Сессия браузера после входа в CRM. Ответ `403`, `Authentication credentials were not provided.`
- Ключ из таблицы DRF `authtoken_token`. `IntegrationTokenAuthentication` стоит первым и на неизвестный ключ сразу отвечает `403` `Invalid integration token.` До `TokenAuthentication` запрос не доходит.
- `UMNIK_TOKEN`. Это другой контур: `/api/umnik/...`.

Пустой заголовок, ключ с `is_active=False` и ключ выключенного пользователя дают `403`. Отдельного `401` у этого view нет: класс аутентификации не задаёт `WWW-Authenticate`, и DRF отдаёт отказ как Forbidden.

Тесты `deals.tests.PluginProjectVersionCreateApiTests` всё ещё создают DRF `Token` и ждут `201`/`401`. На текущем коде эти четыре проверки получают `403`. Проверка integration token — `system_settings.tests.IntegrationTokenApiTests`.

## Тело запроса

```json
{
  "project_code": "3МД-Иванов-Пулково",
  "module_count": 3,
  "source": "archicad",
  "plan_pdf_filename": "plan_ivanov_v3.pdf",
  "objects": [
    {
      "guid": "AC-OBJ-001",
      "type": "wall",
      "params": {
        "length_mm": 4200,
        "height_mm": 2800,
        "thickness_mm": 200
      }
    }
  ]
}
```

Обязательны `project_code`, `module_count`, `source`, `objects`. Поле `plan_pdf_filename` можно не передавать.

| Поле | Проверка |
|---|---|
| корень | JSON-объект |
| `project_code` | строка, после `strip()` не пустая |
| `module_count` | целое `1..15` |
| `source` | ровно `archicad` |
| `objects` | непустой массив объектов |
| `objects[].guid` | непустая строка, уникальная внутри этого массива |
| `objects[].type` | непустая строка |
| `objects[].params` | объект, пустой `{}` допустим |
| `plan_pdf_filename` | строка, если поле передано и не `null` |

Ошибка валидации — `400` и одно поле:

```json
{"detail": "objects[].guid must be unique inside payload."}
```

Тексты `detail` заданы в `_validate_payload` на английском.

Нюансы проверки, которые уже следуют из кода:

- `module_count: true` в JSON проходит как целое `1` и сохраняет сделке `module_count=1`. Число `3.0` и строка `"3"` отклоняются.
- У сделки в модели допустим `module_count=0`. Плагин ноль не пришлёт: диапазон endpoint `1..15`.
- Уникальность `guid` сравнивает строки как есть. `"A"` и `"A "` — два разных ключа, оба проходят.
- Лишние поля корня (`margin_percent` и любые другие) отбрасываются. Лишние поля внутри объекта (`note` в примере выше) сохраняются в `frozen_data.objects` как пришли.
- Пустая строка `plan_pdf_filename` пропускает запись файла. Строка из одних пробелов создаёт `ProjectFile` с пустым `original_name` и путём на каталог `plan/`.

## Как находится сделка

Поиск идёт по `Deal.project_code_normalized`: `project_code` из payload обрезается по краям, внутренние пробелы сжимаются, строка переводится в нижний регистр. Дефис остаётся.

Текущий код в интерфейсе собирается как `{n}МД-{клиент}-{участок}`, например `3МД-Иванов-Пулково`. Строка `3МД Иванов Пулково` после нормализации — другой ключ. Если в CRM уже есть сделка с дефисами, такой payload создаст вторую сделку.

Если сделка найдена:

- `project_code` в базе не переписывается. В ответе возвращается код, который уже хранится.
- Статус сделки не меняется.
- Если `module_count` в payload другой, поле сделки обновляется.
- Клиент и менеджер не назначаются.

Если сделки нет, создаётся новая:

- `project_code` = payload без крайних пробелов
- `status=orphan`
- `module_count` из payload
- `client` и `assigned_manager` пустые
- `margin_percent` — значение модели по умолчанию `30`, не `default_margin_percent` из бизнес-настроек

Orphan без клиента попадает в список «Новые лиды» на Главной вместе со статусом `new`. Каталог файлов такой сделки: `clients/client-unknown/projects/<id>-<slug>/`.

## Что записывается

Каждый успешный `POST` вызывает `Deal.create_new_version(source='archicad')`. Номер версии — предыдущий максимум плюс один. Статус новой версии — `draft`. Предыдущие версии, включая прежний `draft`, свой статус не меняют. На одной сделке могут одновременно лежать несколько черновиков.

`create_new_version` создаёт на диске пустые каталоги `versions/vN/plan` и `versions/vN/quote`. Содержимое прошлого `frozen_data` в новую версию не копируется.

Затем в `frozen_data` пишется только снимок плагина:

```json
{
  "contract_version": "v0-draft",
  "project_code": "3МД-Иванов-Пулково",
  "module_count": 3,
  "source": "archicad",
  "objects": []
}
```

`project_code` внутри JSON — строка из payload после `strip()`, даже если у найденной сделки в базе другое написание. Полей `config_inputs`, `calculation`, `electrical`, `objects` конфигуратора здесь нет.

Карточка сделки и чат умника берут черновик с наибольшим `version_number`. После импорта это новая версия плагина. Сохранённые входы конфигуратора остаются в предыдущем черновике, а форма на карточке открывается с начальными значениями по умолчанию, потому что в актуальном `frozen_data` нет `config_inputs`. Колонка суммы в списке сделок у руководства читает `calculation` последней версии: после импорта она пустая, пока на этом черновике снова не сохранят расчёт.

`ChangeLog` импорт не пишет. Уведомление сотрудникам не создаётся. В ленту Главной попадает `AuditEvent` с типом `project_version.imported` и текстом «пришла версия из ArchiCAD». В payload: `deal_id`, `project_code` сделки, `source`, `created_deal`. IP и User-Agent пустые: `record_domain_event` вызывается без `request`.

Запись не обёрнута в `transaction.atomic`. `create_new_version` читает последний номер и создаёт следующий без блокировки строки сделки. Уникальность — ограничение `(deal, version_number)`.

## Имя PDF

`plan_pdf_filename` — только имя. Сервер отбрасывает каталоги: из `plans/ivanov-v3.pdf` остаётся `ivanov-v3.pdf`.

Дальше:

- в `ProjectVersion.plan_pdf_path` пишется относительный путь `.../versions/vN/plan/<имя>`;
- создаётся `ProjectFile`: `source=designer`, `category=pdf`, `size_bytes=0`, `original_name` = это имя, `project_version` = новая версия;
- `plan_uploaded_at` и `plan_preview_png_path` не заполняются;
- байты файла на диск не пишутся.

Открытие такого `ProjectFile` (`GET /deals/files/<id>/open/`) отвечает `404`, пока файл не появится на диске другим путём. Категория всегда `pdf`, даже если расширение другое.

Отдельной загрузки PDF у этого endpoint нет: ни multipart, ни base64.

## Ответ `201`

```json
{
  "deal_id": 12,
  "project_code": "3МД-Иванов-Пулково",
  "project_version_id": 34,
  "version_number": 2,
  "created_deal": false
}
```

`created_deal: true` — в этом запросе создана новая сделка со статусом `orphan`.

## Пример

Ключ берите из `/settings/integrations/` и в команды с секретом не подставляйте в документацию. Схема вызова:

```bash
curl -sS -X POST "http://localhost:8001/api/plugin/project-versions/" \
  -H "Authorization: Bearer $INTEGRATION_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "project_code": "3МД-Иванов-Пулково",
    "module_count": 3,
    "source": "archicad",
    "objects": [
      {"guid": "AC-OBJ-001", "type": "wall", "params": {"length_mm": 4200}}
    ]
  }'
```

Перед отправкой сверьте `project_code` с карточкой: дефисы и написание должны совпасть после нормализации регистра и пробелов.

## Что endpoint пока не делает

Это текущее поведение кода, не план.

- Нет сравнения версий по `guid` и нет денежного diff.
- `objects[]` не перекладываются в поля конфигуратора и не запускают `calculate_config`.
- Наценка, договорная цена, санузлы и доп. опции из плагина не принимаются и не меняются. Исключение на сделке — `module_count`.
- Коммерческий статус сделки после импорта остаётся прежним. Новая сделка остаётся `orphan`, пока её статус не сменят в CRM.
- PDF плана этим запросом не загружается.

Задуманный контур «плагин → diff → цена» описан в `ARCHITECTURE.md` как целевая схема. Живой контракт — этот файл.

## Где смотреть

| Что | Где |
|---|---|
| View и валидация | `deals/api_views.py` |
| Маршрут | `core/urls.py` |
| Проверка ключа | `system_settings/authentication.py` |
| Выпуск ключа | `system_settings/views.py`, `templates/system_settings/integrations.html` |
| Новая версия и каталоги | `Deal.create_new_version`, `deals/services/storage_paths.py` |
| Событие | `system_settings/events.py`, лента `deals/services/activity_feed.py` |
| Тесты ключа | `system_settings/tests.py` |
