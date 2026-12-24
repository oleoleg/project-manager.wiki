# Архитектура приложения

Страница для будущих разработчиков. Описывает, как устроен код, где что лежит и как взаимодействуют части системы.

## Общий обзор

**Project Manager** — это монолитное веб-приложение на Go с встроенным HTTP-сервером. Работает как служба Windows. 
Архитектура разделена на две части: **Сервер** (Служба + Трей) и **Клиент** (Агент).

Схема взаимодействия:

Пользователь → Браузер → Служба (HTTP-сервер) → PostgreSQL

Плюс отдельно:

Браузер → (протокол pm-agent://) → Агент (на ПК пользователя) → Проводник Windows / Нативные программы

## Стек

| Компонент | Технология |
|---|---|
| Язык | Go 1.22+ |
| HTTP-роутер | go-chi/chi v5 |
| База данных | PostgreSQL 14+ |
| Драйвер БД | jackc/pgx v5 (pgxpool) |
| Миграции | golang-migrate/migrate v4 |
| Аутентификация | bcrypt + gorilla/sessions |
| Служба Windows | kardianos/service |
| Трей / Агент | energye/systray |
| Шаблоны | html/template (стандартная библиотека) |
| Фронтенд | HTML + CSS + ванильный JS |

## Структура проекта

    project-manager/
    ├── cmd/
    │   ├── app/                    # Служба (точка входа)
    │   │   ├── main.go
    │   │   └── assets/icon.ico
    │   ├── tray/                   # Трей (для админа)
    │   │   ├── main.go
    │   │   └── assets/icon.ico
    │   └── agent/                  # Агент (для пользователей)
    │       ├── main.go
    │       ├── dialog_windows.go   # Работа с Windows-диалогами
    │       └── assets/icon.ico
    │
    ├── internal/                   # Внутренние пакеты (не экспортируются)
    │   ├── config/                 # Загрузка конфигурации из .env
    │   ├── db/                     # Работа с БД
    │   │   ├── db.go               # Подключение, миграции
    │   │   ├── users.go            # Репозиторий пользователей
    │   │   ├── contracts.go        # Репозиторий договоров
    │   │   ├── stages.go           # Репозиторий этапов
    │   │   ├── stage_costs.go      # Репозиторий затрат
    │   │   ├── acts.go             # Репозиторий актов и приложений
    │   │   ├── counterparties.go   # Репозиторий контрагентов
    │   │   └── migrations/         # SQL-миграции
    │   │
    │   ├── handlers/               # HTTP-обработчики
    │   │   ├── auth.go
    │   │   ├── dashboard.go
    │   │   ├── contracts.go
    │   │   ├── stages.go
    │   │   ├── acts.go
    │   │   ├── counterparties.go
    │   │   ├── admin_users.go
    │   │   └── settings.go
    │   │
    │   ├── middleware/             # Промежуточное ПО
    │   │   └── auth.go             # Проверка сессии, ролей, владельца
    │   │
    │   ├── models/                 # Доменные типы
    │   │   ├── user.go
    │   │   ├── contract.go
    │   │   ├── stage.go
    │   │   ├── stage_cost.go
    │   │   ├── act.go
    │   │   └── counterparty.go
    │   │
    │   └── services/               # Бизнес-логика
    │       ├── auth.go
    │       ├── session.go
    │       ├── contract.go
    │       ├── stage.go
    │       ├── stage_cost.go
    │       ├── act.go
    │       ├── counterparty.go
    │       ├── user.go
    │       └── money.go            # Парсинг денежных значений
    │
    ├── web/
    │   ├── templates/              # HTML-шаблоны
    │   └── static/                 # CSS, JS
    │       ├── css/
    │       │   ├── variables.css
    │       │   ├── base.css
    │       │   └── acts.css
    │       │
    │       └── js/
    │           ├── app.js          # глобальные скрипты, например Flash-плашки
    │           ├── act_kinds.js    # Словарь видов актов
    │           └── formats.js      # Форматирование денег, форматирование полей
    │
    ├── installer/                  # Inno Setup
    │   ├── setup-server.iss        # Скрипт сборки сервера
    │   ├── setup-agent.iss         # Скрипт сборки агента
    │   └── assets/icon.ico
    │
    ├── build.bat                   # Сборка dist/
    ├── install.bat                 # Установка службы
    ├── uninstall.bat               # Удаление службы
    ├── package.bat                 # Сборка dist + инсталляторы
    └── README.md

## Слои приложения

Приложение построено по классической слоистой схеме. Каждый слой зависит только от слоя ниже.

### 1. cmd — точки входа

Три бинарника:

- **cmd/app/main.go** — служба. Содержит `program` (реализация интерфейса `service.Service`), функцию `startHTTPServer` (запуск всего приложения) и `main` (управление флагами `-install`, `-remove`).
- **cmd/tray/main.go** — трей. Управляет службой через `sc.exe`, показывает иконку в панели.
- **cmd/agent/main.go** — агент. Обрабатывает URL-протокол `pm-agent://`, показывает диалоги выбора файлов и папок, открывает проводник. Не имеет доступа к БД.

### 2. handlers — HTTP-слой

Принимают HTTP-запросы, парсят форму, вызывают сервисы, рендерят шаблоны. Не содержат бизнес-логики.

Пример: `ContractHandler.Create` — читает форму, валидирует через сервис, при ошибке возвращает форму с сообщением, при успехе — редирект.

### 3. services — бизнес-логика

Содержит правила: валидацию, пересчёты, права. Обращается к репозиториям за данными.

Пример: `ContractService.Validate` — проверяет ID, обязательные поля. `StageCostService.Recalculate` — пересчитывает ФОТп и коэф по правилам замков.

### 4. db — доступ к данным

Репозитории. Каждая сущность — свой файл. Все запросы на SQL через pgx. Никаких ORM.

Пример: `ContractRepo.GetByID` — один SELECT по id.

### 5. models — доменные типы

Простые структуры без логики. Соответствуют таблицам БД.

## Поток данных (пример: создание договора)

1. Пользователь заполняет форму на `/contracts/new` и нажимает «Сохранить».
2. `POST /contracts` → `ContractHandler.Create`.
3. Хендлер вызывает `parseContractForm` — собирает `models.Contract` из формы.
4. Хендлер вызывает `ContractService.Create`.
5. Сервис вызывает `Validate` — проверяет формат ID, обязательные поля.
6. Если ошибка — возврат в хендлер, рендер формы с сообщением.
7. Если OK — `ContractRepo.Create` выполняет `INSERT`.
8. Хендлер делает редирект на `/contracts`.

## Работа с БД

### Подключение

`internal/db/db.go` — функция `Connect`:

1. Подключается к служебной БД `postgres`.
2. Если целевой БД нет — создаёт её через `CREATE DATABASE`.
3. Подключается к целевой БД.
4. Прогоняет миграции.
5. Возвращает пул соединений `*pgxpool.Pool`.

### Миграции

Лежат в `internal/db/migrations/`. Формат имени:

    0001_init.up.sql
    0001_init.down.sql
    0002_xxx.up.sql
    0002_xxx.down.sql

Встраиваются в бинарник через `embed` и применяются автоматически при старте.

**Правило:** после создания новой миграции — не забывай `down.sql`. Иначе мигратор может повести себя странно.

### Схема БД

Подробно — в файле `0001_init.up.sql`. Кратко:

- `users`, `roles` — пользователи и роли;
- `counterparties` — контрагенты;
- `contracts`, `contract_cards` — договоры и карточки;
- `stages`, `stage_costs` — этапы и затраты;
- `acts`, `act_attachments`, `act_stages` — акты, приложения, связи с этапами;
- справочники: `contract_statuses`, `contract_types`, `stage_statuses`, `work_kinds`, `procurement_card_statuses`, `tracking_statuses`.

## Аутентификация

1. Пользователь вводит логин и пароль.
2. `AuthService.Authenticate` ищет пользователя в БД и проверяет bcrypt-хеш пароля.
3. При успехе — создаётся сессия (cookie `pm_session` с ID пользователя).
4. Cookie подписана `SESSION_SECRET` (gorilla/sessions).
5. При каждом запросе middleware `Auth` читает cookie, находит пользователя в БД, кладёт в контекст.
6. `RequireAuth` пропускает только тех, у кого пользователь в контексте.
7. `RequireRole` — только указанные роли.
8. `RequireContractOwnerOrRoles` — роли из списка или ответственный по договору.

**Важно:** при смене `SESSION_SECRET` все сессии становятся невалидными. Пользователи должны залогиниться заново.

## Роли и middleware

Цепочка middleware для защищённых роутов:

    Auth → RequireAuth → [RequireRole / RequireContractOwnerOrRoles] → Handler