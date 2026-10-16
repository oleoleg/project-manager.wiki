# База данных

Страница для разработчиков. Описывает схему БД, миграции и правила работы с PostgreSQL.

## Общая информация

- **СУБД:** PostgreSQL 14+
- **Имя БД:** `project_manager` (prod) / `project_manager_dev` (dev)
- **Кодировка:** UTF-8
- **Драйвер:** jackc/pgx v5 (`pgxpool`)
- **Миграции:** golang-migrate v4 (встроены через `embed`)

## Как устроена инициализация

При старте сервер делает следующее (`internal/db/db.go`):

1. Подключается к служебной БД `postgres`.
2. Проверяет, существует ли целевая БД (имя из `.env`).
3. Если нет — выполняет `CREATE DATABASE`.
4. Подключается к целевой БД.
5. Прогоняет миграции из `internal/db/migrations/`.
6. Возвращает пул соединений `*pgxpool.Pool`.

**При первом запуске** создаётся всё автоматически. Никаких ручных `CREATE DATABASE` не нужно.

## Таблица migrations

Служебная таблица `schema_migrations` создаётся автоматически:

| Колонка | Тип | Значение |
|---|---|---|
| version | bigint | Последняя применённая версия |
| dirty | boolean | Если true — миграция упала |

**Правила:**

- Не редактировать `schema_migrations` вручную, если не понимаешь последствий.
- При `dirty = true` — разбираться, что упало, откатывать, запускать заново.
- Если миграция применена, но её файлы удалены — `version` нужно сбросить вручную.

## Как устроены миграции

Имена файлов:
```
0001_init.up.sql
0001_init.down.sql
0002_contract_responsibles.up.sql
0002_contract_responsibles.down.sql
...
```

**Правило:** всегда создавай **пару** файлов `.up.sql` и `.down.sql`. Если пары нет — мигратор может повести себя непредсказуемо.

**Формат:** только SQL без обёрток. Мигратор сам выполняет файл в транзакции.

**Порядок:** цифры в начале имени. `0001`, `0002`, `0003`... Порядок применения — по номеру.

## Схема БД

### Справочники

| Таблица | Назначение |
|---|---|
| roles | Роли пользователей (admin, rp_chief, director, rp, accountant) |
| contract_statuses | Статусы договора (0–5) |
| contract_types | Типы договора (Подряд, Сервис, Поставка, Остальное) |
| stage_statuses | Статусы этапа (0–5) |
| work_kinds | Виды работ (ПИР, СМР, ПНР и т. п.) |
| procurement_card_statuses | Статусы карты закупки |
| tracking_statuses | Статусы «Отслеживать / Не отслеживать» |

Все справочники заполняются при миграции `0001_init`. Строки добавляются с `ON CONFLICT DO NOTHING`.

### Пользователи

**users**

| Колонка | Тип | Описание |
|---|---|---|
| id | bigserial PK | |
| username | text unique | Логин |
| full_name | text | ФИО |
| password_hash | text | bcrypt-хеш |
| role_code | text FK → roles | Роль |
| is_active | boolean | Активность |
| theme | text | light / dark |
| hide_financials | boolean | Скрывать ли затраты |
| created_at, updated_at | timestamptz | |

### Контрагенты

**counterparties**

| Колонка | Тип | Описание |
|---|---|---|
| id | text PK | 4 цифры, проверяется CHECK |
| name | text | Полное название |
| partner, short_name | text | |
| address_actual, address_legal | text | |
| url_workplace, url_servicework, url_salesprep | text | |
| created_at, updated_at | timestamptz | |

### Договоры

**contracts**

| Колонка | Тип | Описание |
|---|---|---|
| id | text PK | Формат NNNN-AA (CHECK) |
| contract_number | text | |
| contract_date | date | |
| work_name | text | |
| responsible_person | text | ФИО (устаревшее) |
| responsible_user_id | bigint FK → users | Ответственный РП |
| status_code | smallint FK → contract_statuses | |
| counterparty_id | text FK → counterparties | |
| workshop, project_url | text | |
| procurement_card_status | text FK | |
| extra_details | text | |
| finplan_status, plan_schedule_status | text FK → tracking_statuses | |
| short_name | text | |
| contract_type | text FK → contract_types | |
| server_path | text | Путь к папке проекта |
| created_at, updated_at | timestamptz | |

**contract_cards**

Дополнительные параметры договора — сейчас только `overhead_percent` (накладные расходы).

### Этапы

**stages**

| Колонка | Тип | Описание |
|---|---|---|
| guid | uuid PK | |
| contract_id | text FK → contracts | ON DELETE CASCADE |
| row_order | integer | Порядок отображения |
| stage_number, name | text | |
| cost, closed_by_acts | numeric(15,2) | |
| closed_by_acts_manual | boolean | Ручной/авто режим |
| vat_percent, advance_percent | numeric(5,2) | |
| start_conditions, end_conditions | text | |
| close_date_plan | date | |
| responsible_person | text | |
| status_code | smallint FK | |
| work_kind_code | text FK | |
| note | text | |
| created_at, updated_at | timestamptz | |

### Затраты этапа

**stage_costs**

| Колонка | Тип | Описание |
|---|---|---|
| guid | uuid PK | |
| stage_guid | uuid FK → stages | ON DELETE CASCADE |
| work_kind_code | text FK | |
| cost, fot_plan | numeric(15,2) | |
| labor_days, rate_per_day | numeric | |
| travel_expenses, equipment_sale, equipment_cost | numeric | |
| subcontract, commission, other_expenses | numeric | |
| locked_field | text | Замки (список через запятую) |
| created_at, updated_at | timestamptz | |

### Акты и приложения

**acts**

| Колонка | Тип | Описание |
|---|---|---|
| guid | uuid PK | |
| kind, kind_custom | text | Вид акта |
| name | text | Номер + дата |
| amount | numeric(15,2) | Сумма без НДС |
| sign_date | date | |
| file_path | text | Путь к файлу |
| note | text | |
| distribution_expanded | boolean | Свёрнут ли блок распределения |
| created_at, updated_at | timestamptz | |

**act_stages** (связь акта с этапами, M:N)

| Колонка | Тип |
|---|---|
| act_guid | uuid FK → acts ON DELETE CASCADE |
| stage_guid | uuid FK → stages ON DELETE CASCADE |
| amount | numeric(15,2) |
| PK | (act_guid, stage_guid) |

**act_attachments** (информационные акты)

| Колонка | Тип |
|---|---|
| guid | uuid PK |
| act_guid | uuid FK → acts ON DELETE CASCADE |
| kind, kind_custom | text |
| name | text |
| file_path | text |
| note | text |
| created_at, updated_at | timestamptz |

## Правила работы с БД

### ON DELETE CASCADE

Удаление договора **удаляет**:

- все этапы;
- все затраты этапов;
- все акты и приложения этапа;
- все связи `act_stages`.

Это сделано специально — чтобы не оставлять «мусор» при удалении.

### Никаких ORM

Все запросы — сырой SQL. Причины:

- полный контроль над запросом;
- прозрачность (видно, что выполняется);
- проще отлаживать.

### Значения NULL vs пустая строка

Для FK-полей **пустая строка недопустима** — только `NULL` или валидное значение. В коде есть хелпер `nullIfEmpty`.

### Транзакции

Используются там, где есть несколько связанных операций:

- создание акта + привязки к этапам;
- обновление акта + перезапись связей;
- массовые операции.

## Как добавить новую миграцию

1. Создай два файла в `internal/db/migrations/`:
   - `NNNN_имя_миграции.up.sql`;
   - `NNNN_имя_миграции.down.sql`.
2. В `.up.sql` — изменения схемы. В `.down.sql` — обратные изменения.
3. Перезапусти приложение — миграция применится автоматически.

**Проверка:**

```sql
SELECT version, dirty FROM schema_migrations;
```
Должно быть `version = N`, `dirty = false`.

## Как откатить миграцию вручную

Если что-то пошло не так:

1. Открой pgAdmin → Query Tool.
2. Проверь `SELECT version, dirty FROM schema_migrations;`.
3. Если `dirty = true` — миграция упала на середине. Смотри лог, выясни, что успело примениться.
4. Откати руками (удали таблицы/колонки).
5. Установи новое значение:

UPDATE schema_migrations SET version = N-1, dirty = false;

Где **N** — номер упавшей миграции. Значение `N-1` — предыдущая успешная версия.

6. Перезапусти приложение.

**Важно:** перед откатом убедись, что не осталось «половинчатых» изменений. Мигратор не откатит их сам — придётся удалять вручную.

## Как пересоздать БД с нуля

Иногда нужно сбросить всё и начать заново:

1. Останови службу.
2. Открой pgAdmin → удали БД `project_manager`.
3. Запусти службу — БД создастся заново, миграции применятся автоматически.

**Внимание:** все данные потеряются. Делай так только на dev-базе или после бэкапа.

## Синхронизация dev и prod БД

Если хочешь перенести данные из prod в dev (или наоборот):

1. В pgAdmin → правый клик на БД → **Backup** → формат **Custom** → сохрани в файл.
2. В целевой БД → правый клик → **Restore** → выбери файл.
3. Сними галки «Owner» и «Privileges» при восстановлении.

**Порядок действий, чтобы не получить ошибок:**

- Сначала **останови службу**, которая пишет в целевую БД.
- Удали схему в целевой БД или используй ключ `--clean` (в pgAdmin — галка «Clean before restore»).
- Восстанови дамп.
- Запусти службу.

## Полезные SQL-запросы

### Проверить версию миграций

SELECT version, dirty FROM schema_migrations;

### Посмотреть все таблицы

SELECT table_name FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;

### Посмотреть колонки конкретной таблицы

SELECT column_name, data_type FROM information_schema.columns
WHERE table_schema = 'public' AND table_name = 'stages'
ORDER BY ordinal_position;

### Найти пустые FK-ссылки (для проверки)

SELECT id FROM contracts WHERE counterparty_id IS NULL;

### Размер БД

SELECT pg_size_pretty(pg_database_size('project_manager'));

## Что дальше

- **Архитектура** — общая структура проекта
- **Решение проблем** — типичные ошибки

