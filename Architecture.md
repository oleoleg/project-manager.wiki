# Архитектура приложения

Страница для будущих разработчиков. Описывает, как устроен код, где что лежит и как взаимодействуют части системы.

## Общий обзор

**Project Manager** — это монолитное веб-приложение на Go с встроенным HTTP-сервером. Работает как служба Windows, рядом живёт отдельный трей-процесс для управления службой.

Схема взаимодействия:

Пользователь → Браузер → Служба (HTTP-сервер) → PostgreSQL

Плюс отдельно:

Служба Windows ↔ Трей-процесс (управление через sc.exe)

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
| Трей | energye/systray |
| Шаблоны | html/template (стандартная библиотека) |
| Фронтенд | HTML + CSS + ванильный JS |

## Структура проекта

```
project-manager/
├── cmd/
│ ├── app/ # Служба (точка входа)
│ │ ├── main.go
│ │ └── assets/icon.ico
│ └── tray/ # Трей (точка входа)
│ ├── main.go
│ ├── dialog_windows.go # Работа с Windows-диалогами
│ └── assets/icon.ico
│
├── internal/ # Внутренние пакеты (не экспортируются)
│ ├── config/ # Загрузка конфигурации из .env
│ ├── db/ # Работа с БД
│ │ ├── db.go # Подключение, миграции
│ │ ├── users.go # Репозиторий пользователей
│ │ ├── contracts.go # Репозиторий договоров
│ │ ├── stages.go # Репозиторий этапов
│ │ ├── stage_costs.go # Репозиторий затрат
│ │ ├── acts.go # Репозиторий актов и приложений
│ │ ├── counterparties.go # Репозиторий контрагентов
│ │ └── migrations/ # SQL-миграции
│ │
│ ├── handlers/ # HTTP-обработчики
│ │ ├── auth.go
│ │ ├── dashboard.go
│ │ ├── contracts.go
│ │ ├── stages.go
│ │ ├── acts.go
│ │ ├── counterparties.go
│ │ ├── admin_users.go
│ │ └── settings.go
│ │
│ ├── middleware/ # Промежуточное ПО
│ │ └── auth.go # Проверка сессии, ролей, владельца
│ │
│ ├── models/ # Доменные типы
│ │ ├── user.go
│ │ ├── contract.go
│ │ ├── stage.go
│ │ ├── stage_cost.go
│ │ ├── act.go
│ │ └── counterparty.go
│ │
│ └── services/ # Бизнес-логика
│ ├── auth.go
│ ├── session.go
│ ├── contract.go
│ ├── stage.go
│ ├── stage_cost.go
│ ├── act.go
│ ├── counterparty.go
│ ├── user.go
│ └── money.go # Парсинг денежных значений
│
├── web/
│ ├── templates/ # HTML-шаблоны
│ └── static/ # CSS, JS
│ ├── style.css
│ ├── app.js # Форматирование денег, форматирование полей
│ └── act_kinds.js # Словарь видов актов
│
├── installer/ # Inno Setup
│ ├── setup.iss
│ └── assets/icon.ico
│
├── build.bat # Сборка dist/
├── install.bat # Установка службы
├── uninstall.bat # Удаление службы
├── package.bat # Сборка dist + инсталлятор
└── README.md
```