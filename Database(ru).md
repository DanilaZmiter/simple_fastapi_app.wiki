# Схема БД: Система управления компанией (MVP)

> 8 таблиц, все связи, примеры данных. Для документации проекта и для проверки миграций.

## Содержание

1. [Карта связей](#карта-связей)
2. [users](#1-users)
3. [companies](#2-companies)
4. [departments](#3-departments)
5. [employees](#4-employees)
6. [projects](#5-projects)
7. [project_types](#6-project_types)
8. [project_members](#7-project_members)
9. [tasks](#8-tasks)
10. [Enums](#enums)
11. [Порядок создания](#порядок-создания-таблиц)
12. [Сценарии и данные](#сценарии-и-данные)

---

## Карта связей

```
users (1) ────1:1──── (1) employees
                        │
                        ├─N:1── companies
                        ├─N:1── departments (nullable)
                        ├─1:N── projects (как manager)
                        ├─1:N── project_members
                        ├─1:N── tasks (как assignee)
                        └─1:N── tasks (как author)

companies (1) ──1:N── departments (self-tree через parent_id)
companies (1) ──1:N── projects
companies (1) ──1:N── employees

projects (1) ──1:1── project_types
projects (1) ──1:N── project_members
projects (1) ──1:N── tasks
projects (1) ──N:1── employees (manager, nullable)

projects (M) ──N:M── employees   (через project_members)
tasks   (M) ──N:M── employees   (assignee + author, две FK)

tasks (1) ──1:N── tasks (self-tree через parent_id)
departments (1) ──1:N── departments (self-tree через parent_id)
```

---

## 1. `users`

> Только аутентификация. Персональные данные — в `employees`.

### Колонки

| Поле | Тип | Ограничения | Связь |
|---|---|---|---|
| `id` | `int` | PK, autoincrement | — |
| `email` | `varchar(255)` | NOT NULL, UNIQUE, INDEX | — |
| `hashed_password` | `varchar` | NOT NULL | — |
| `is_active` | `bool` | NOT NULL, default `true` | — |
| `created_at` | `datetime` | NOT NULL, default `now()` | — |
| `updated_at` | `datetime` | NOT NULL, default `now()`, onupdate | — |

### CHECK-constraints

| Имя | Условие |
|---|---|
| `check_email_length` | `length(email) > 9` |

### Пример данных

| id | email | hashed_password | is_active | created_at |
|---|---|---|---|---|
| 1 | `ivan@company.ru` | `$2b$12$abc...` | `true` | `2026-01-10 09:00:00` |
| 2 | `anna@company.ru` | `$2b$12$def...` | `true` | `2026-01-10 09:05:00` |
| 3 | `petr@company.ru` | `$2b$12$ghi...` | `false` | `2026-01-10 09:10:00` |

> `petr` — зарегистрировался, но ещё не активирован (не присоединился к компании).

---

## 2. `companies`

### Колонки

| Поле | Тип | Ограничения | Связь |
|---|---|---|---|
| `id` | `int` | PK | — |
| `name` | `varchar(120)` | NOT NULL | — |
| `description` | `varchar(1000)` | NULL | — |
| `type` | `enum(CompanyTypes)` | NOT NULL | — |
| `owner_id` | `int` | NOT NULL, FK → `users.id` (RESTRICT) | N:1 → `users` |
| `created_at` | `datetime` | NOT NULL | — |
| `updated_at` | `datetime` | NOT NULL | — |

### Пример данных

| id | name | description | type | owner_id |
|---|---|---|---|---|
| 1 | `Ромашка` | `Студия веб-разработки` | `llc` | 1 |
| 2 | `Лютик` | NULL | `ip` | 2 |

> `owner_id` — FK на `users`, а не на `employees`. Почему? Владелец компании — это **аккаунт**, он существует до того, как стать сотрудником. Первый `employee` создаётся с `role=OWNER` **и** `company.owner_id` указывает на того же `user`.

---

## 3. `departments`

> Дерево отделов внутри компании. `parent_id` → self-FK.

### Колонки

| Поле | Тип | Ограничения | Связь |
|---|---|---|---|
| `id` | `int` | PK | — |
| `company_id` | `int` | NOT NULL, FK → `companies.id` (CASCADE), INDEX | N:1 → `companies` |
| `name` | `varchar(120)` | NOT NULL | — |
| `parent_id` | `int` | NULL, FK → `departments.id` (SET NULL) | self N:1 |
| `created_at` | `datetime` | NOT NULL | — |
| `updated_at` | `datetime` | NOT NULL | — |

### Пример данных (компания «Ромашка», `company_id=1`)

| id | company_id | name | parent_id |
|---|---|---|---|
| 10 | 1 | `IT` | NULL |
| 11 | 1 | `Backend` | 10 |
| 12 | 1 | `Frontend` | 10 |
| 13 | 1 | `HR` | NULL |
| 14 | 1 | `Sales` | NULL |

```
IT (10)
├── Backend (11)
└── Frontend (12)
HR (13)
Sales (14)
```

### Пример данных (компания «Лютик», `company_id=2`)

| id | company_id | name | parent_id |
|---|---|---|---|
| 20 | 2 | `Engineering` | NULL |
| 21 | 2 | `QA` | 20 |

> **Важно:** `department.company_id` и `parent.company_id` должны совпадать. Это **не проверяется на уровне БД** — проверка в сервисном слое при создании/перемещении отдела.

---

## 4. `employees`

> Членство пользователя в компании + профиль. 1:1 с `users`.

### Колонки

| Поле | Тип | Ограничения | Связь |
|---|---|---|---|
| `id` | `int` | PK | — |
| `user_id` | `int` | NOT NULL, **UNIQUE**, FK → `users.id` (CASCADE) | 1:1 → `users` |
| `company_id` | `int` | NOT NULL, FK → `companies.id` (CASCADE) | N:1 → `companies` |
| `department_id` | `int` | NULL, FK → `departments.id` (SET NULL) | N:1 → `departments` |
| `first_name` | `varchar(40)` | NOT NULL | — |
| `last_name` | `varchar(40)` | NOT NULL | — |
| `bio` | `text` | NULL | — |
| `role` | `enum(EmployeeRoles)` | NOT NULL, default `employee` | — |
| `hired_at` | `date` | NOT NULL, default `today` | — |
| `fired_at` | `date` | NULL | — |
| `created_at` | `datetime` | NOT NULL | — |
| `updated_at` | `datetime` | NOT NULL | — |

### Пример данных

| id | user_id | company_id | department_id | first_name | last_name | role | hired_at | fired_at |
|---|---|---|---|---|---|---|---|---|
| 100 | 1 | 1 | NULL | `Иван` | `Петров` | `owner` | `2026-01-10` | NULL |
| 101 | 2 | 1 | 11 | `Анна` | `Сидорова` | `manager` | `2026-01-15` | NULL |
| 102 | 4 | 1 | 12 | `Олег` | `Кузнецов` | `employee` | `2026-02-01` | NULL |
| 103 | 5 | 2 | 20 | `Мария` | `Иванова` | `owner` | `2026-01-20` | NULL |
| 104 | 6 | 1 | 13 | `Пётр` | `Смирнов` | `employee` | `2024-03-01` | `2025-12-31` |

> **`fired_at` не NULL** — уволенный сотрудник. Не удаляется из БД (история), но `fired_at` ставится. Активные — `fired_at IS NULL`.
>
> **`department_id=NULL`** у владельца — он не привязан к отделу, это нормально.
>
> **Один `user` — один `employee`** (UNIQUE на `user_id`). Если завтра Иван захочет работать в двух компаниях — снимем UNIQUE, добавим `UniqueConstraint(user_id, company_id)`.

---

## 5. `projects`

### Колонки

| Поле | Тип | Ограничения | Связь |
|---|---|---|---|
| `id` | `int` | PK | — |
| `company_id` | `int` | NOT NULL, FK → `companies.id` (CASCADE), INDEX | N:1 → `companies` |
| `name` | `varchar(200)` | NOT NULL | — |
| `description` | `text` | NULL | — |
| `status` | `enum(ProjectStatus)` | NOT NULL, default `draft` | — |
| `manager_id` | `int` | NULL, FK → `employees.id` (SET NULL) | N:1 → `employees` |
| `start_date` | `date` | NULL | — |
| `end_date` | `date` | NULL | — |
| `created_at` | `datetime` | NOT NULL | — |
| `updated_at` | `datetime` | NOT NULL | — |

### Пример данных

| id | company_id | name | status | manager_id | start_date | end_date |
|---|---|---|---|---|---|---|
| 200 | 1 | `Лендинг для клиента` | `active` | 101 | `2026-02-01` | `2026-03-15` |
| 201 | 1 | `Мобильное приложение` | `draft` | NULL | NULL | NULL |
| 202 | 1 | `Рефакторинг CRM` | `on_hold` | 101 | `2026-01-15` | `2026-04-01` |
| 203 | 1 | `Старый проект` | `archived` | NULL | `2024-01-01` | `2024-12-31` |
| 204 | 2 | `Сайт компании` | `active` | 103 | `2026-02-10` | NULL |

> **`manager_id=NULL`** — проект создан, менеджер ещё не назначен. Или менеджер уволился (`SET NULL`).
>
> **`start_date/end_date=NULL`** — проект только в идее, дат ещё нет.
>
> **`status=archived`** — старый проект, не удаляется (для истории).

---

## 6. `project_types`

> 1:1 с `projects`. Классификация проекта по 4 осям. Отдельная таблица, а не колонки в `projects`, потому что не у всех проектов есть тип (nullable-таблица).

### Колонки

| Поле | Тип | Ограничения | Связь |
|---|---|---|---|
| `project_id` | `int` | **PK**, FK → `projects.id` (CASCADE) | 1:1 → `projects` |
| `business_type` | `enum(ProjectBusinessType)` | NOT NULL | — |
| `direction_type` | `enum(ProjectDirection)` | NOT NULL | — |
| `lifecycle_type` | `enum(ProjectLifeCycle)` | NOT NULL | — |
| `difficulty_type` | `enum(ProjectDifficulty)` | NOT NULL | — |

> **Нет `id`** — `project_id` сам по себе PK. Нет `created_at/updated_at` — это справочник, создаётся вместе с проектом.

### Пример данных

| project_id | business_type | direction_type | lifecycle_type | difficulty_type |
|---|---|---|---|---|
| 200 | `client` | `web` | `short_term` | `medium` |
| 201 | `internal` | `mobile` | `long_term` | `high` |
| 202 | `internal` | `backend` | `long_term` | `high` |

> Проект 203 (`archived`) и 204 — **без записи** в `project_types`. Это нормально: 1:1 опциональное.

---

## 7. `project_members`

> M:N между `projects` и `employees` + роль в проекте.

### Колонки

| Поле | Тип | Ограничения | Связь |
|---|---|---|---|
| `id` | `int` | PK | — |
| `project_id` | `int` | NOT NULL, FK → `projects.id` (CASCADE) | N:1 → `projects` |
| `employee_id` | `int` | NOT NULL, FK → `employees.id` (CASCADE) | N:1 → `employees` |
| `role_in_project` | `varchar(80)` | NULL | — |
| `created_at` | `datetime` | NOT NULL | — |
| `updated_at` | `datetime` | NOT NULL | — |

### Уникальность

| Имя | Колонки |
|---|---|
| `uq_project_member` | `(project_id, employee_id)` |

### Пример данных

| id | project_id | employee_id | role_in_project |
|---|---|---|---|
| 300 | 200 | 101 | `manager` |
| 301 | 200 | 102 | `frontend` |
| 302 | 200 | 105 | `backend` |
| 303 | 200 | 106 | `qa` |
| 304 | 201 | 101 | `manager` |
| 305 | 201 | 102 | `frontend` |
| 306 | 202 | 101 | `manager` |
| 307 | 202 | 105 | `backend` |

> **Олег (102)** участвует в двух проектах (200, 201) — M:N в действии.
>
> **Роль в проекте** ≠ **роль в компании**. У Анны `role=manager` в компании, и `role_in_project=manager` в проектах 200 и 201. Но у Олега `role=employee` в компании, и `role_in_project=frontend` в проектах.

---

## 8. `tasks`

### Колонки

| Поле | Тип | Ограничения | Связь |
|---|---|---|---|
| `id` | `int` | PK | — |
| `project_id` | `int` | NOT NULL, FK → `projects.id` (CASCADE) | N:1 → `projects` |
| `title` | `varchar(200)` | NOT NULL | — |
| `description` | `text` | NULL | — |
| `status` | `enum(TaskStatus)` | NOT NULL, default `todo` | — |
| `priority` | `enum(TaskPriority)` | NOT NULL, default `medium` | — |
| `assignee_id` | `int` | NULL, FK → `employees.id` (SET NULL) | N:1 → `employees` |
| `author_id` | `int` | NOT NULL, FK → `employees.id` (RESTRICT) | N:1 → `employees` |
| `parent_id` | `int` | NULL, FK → `tasks.id` (CASCADE) | self N:1 |
| `due_date` | `date` | NULL | — |
| `created_at` | `datetime` | NOT NULL | — |
| `updated_at` | `datetime` | NOT NULL | — |

### Индексы

| Имя | Колонки | Зачем |
|---|---|---|
| `ix_task_project_status` | `(project_id, status)` | «все открытые задачи проекта» |

### Пример данных (проект 200 «Лендинг»)

| id | project_id | title | status | priority | assignee_id | author_id | parent_id | due_date |
|---|---|---|---|---|---|---|---|---|
| 400 | 200 | `Сверстать главную` | `in_progress` | `high` | 102 | 101 | NULL | `2026-02-20` |
| 401 | 200 | `Сверстать форму заявки` | `todo` | `medium` | 102 | 101 | 400 | `2026-02-22` |
| 402 | 200 | `Адаптив под мобилки` | `todo` | `low` | NULL | 101 | 400 | `2026-02-25` |
| 403 | 200 | `Написать API для формы` | `review` | `high` | 105 | 101 | NULL | `2026-02-18` |
| 404 | 200 | `Протестировать форму` | `done` | `medium` | 106 | 101 | 403 | `2026-02-19` |
| 405 | 200 | `Дизайн лендинга` | `done` | `high` | NULL | 101 | NULL | `2026-02-05` |

### Дерево задач

```
Сверстать главную (400)
├── Сверстать форму заявки (401)
└── Адаптив под мобилки (402)

Написать API для формы (403)
└── Протестировать форму (404)

Дизайн лендинга (405)
```

> **`assignee_id=NULL`** у 402 и 405 — задача есть, исполнителя нет.
>
> **`parent_id`** — подзадачи. Удаление 400 каскадно удалит 401 и 402.
>
> **`author_id`** — всегда есть (RESTRICT). Нельзя удалить `employee` 101, пока у него есть задачи как автора. Сначала переназначить/удалить задачи.
>
> **`status=done`** у 404, но `priority=medium` — приоритет не меняется после завершения. Ок.

---

## Enums

### `CompanyTypes`

| Значение | Описание |
|---|---|
| `llc` | ООО |
| `ip` | ИП |
| `jsc` | АО |

### `EmployeeRoles`

| Значение | Описание |
|---|---|
| `owner` | Владелец компании |
| `admin` | Администратор |
| `manager` | Менеджер |
| `employee` | Рядовой сотрудник |

### `ProjectStatus`

| Значение | Описание |
|---|---|
| `draft` | Черновик, ещё не начат |
| `active` | В работе |
| `on_hold` | Приостановлен |
| `completed` | Завершён |
| `archived` | В архиве |

### `ProjectBusinessType`

| Значение | Описание |
|---|---|
| `client` | Клиентский проект |
| `internal` | Внутренний проект |

### `ProjectDirection`

| Значение | Описание |
|---|---|
| `web` | Веб |
| `mobile` | Мобильная разработка |
| `backend` | Бэкенд |
| `data` | Данные/ML |

### `ProjectLifeCycle`

| Значение | Описание |
|---|---|
| `short_term` | До 3 месяцев |
| `long_term` | Больше 3 месяцев |

### `ProjectDifficulty`

| Значение | Описание |
|---|---|
| `low` | Низкая |
| `medium` | Средняя |
| `high` | Высокая |

### `TaskStatus`

| Значение | Описание |
|---|---|
| `todo` | К выполнению |
| `in_progress` | В работе |
| `review` | На проверке |
| `done` | Готово |
| `cancelled` | Отменена |

### `TaskPriority`

| Значение | Описание |
|---|---|
| `low` | Низкий |
| `medium` | Средний |
| `high` | Высокий |
| `urgent` | Срочный |

---

## Порядок создания таблиц

> Для Alembic — строго в этом порядке. Для `create_all` SQLAlchemy сам разберётся.

| # | Таблица | Зависит от |
|---|---|---|
| 1 | `users` | — |
| 2 | `companies` | `users` |
| 3 | `departments` | `companies`, self |
| 4 | `employees` | `users`, `companies`, `departments` |
| 5 | `projects` | `companies`, `employees` |
| 6 | `project_types` | `projects` |
| 7 | `project_members` | `projects`, `employees` |
| 8 | `tasks` | `projects`, `employees`, self |

---

## Сценарии и данные

### Сценарий 1: Регистрация компании

**Запрос:** пользователь регистрируется и создаёт компанию.

**Что происходит в БД (в одной транзакции):**

| Шаг | Таблица | Действие |
|---|---|---|
| 1 | `users` | INSERT: `email`, `hashed_password`, `is_active=true` |
| 2 | `companies` | INSERT: `name`, `type`, `owner_id = user.id` |
| 3 | `employees` | INSERT: `user_id`, `company_id`, `first_name`, `last_name`, `role=OWNER` |

**Результат:** в `users` 1 запись, в `companies` 1, в `employees` 1 с `role=owner`.

**Проверка инварианта:** `companies.owner_id == employees.user_id` для `role=owner`. Это **не проверяется на уровне БД** — только в сервисном слое.

### Сценарий 2: Добавление сотрудника

**Запрос:** owner приглашает сотрудника по email.

**Что происходит:**

| Шаг | Таблица | Действие |
|---|---|---|
| 1 | `users` | INSERT (если email новый): `is_active=false` (ждёт подтверждения) |
| 2 | `employees` | INSERT: `role=employee`, `department_id=NULL` |

**Результат:** новый `employee` с `role=employee`. Позже owner может:
- Назначить отдел (`UPDATE employees SET department_id = ...`)
- Повысить роль (`UPDATE employees SET role = 'manager'`)
- Добавить в проект (`INSERT project_members`)

### Сценарий 3: Увольнение сотрудника

**Запрос:** owner увольняет сотрудника.

**Что происходит:**

| Шаг | Таблица | Действие |
|---|---|---|
| 1 | `employees` | UPDATE: `fired_at = today` |
| 2 | `project_members` | DELETE: убрать из проектов (или оставить для истории) |
| 3 | `tasks` | UPDATE: `assignee_id = NULL` для его задач (автоматически, `SET NULL`) |

**Результат:** `employee` остаётся в БД (история), но `fired_at` не NULL. Задачи, где он был исполнителем, — без исполнителя. Задачи, где он автор, — **нельзя удалить** (RESTRICT), нужно сначала переназначить автора или удалить задачи.

### Сценарий 4: Удаление проекта

**Запрос:** owner удаляет проект.

**Что происходит (каскадом):**

| Шаг | Таблица | Действие |
|---|---|---|
| 1 | `projects` | DELETE: `id = 200` |
| 2 | `project_types` | DELETE: `project_id = 200` (CASCADE) |
| 3 | `project_members` | DELETE: `project_id = 200` (CASCADE) |
| 4 | `tasks` | DELETE: `project_id = 200` (CASCADE) |

**Результат:** проект и всё его содержимое исчезли. Если нужна история — используй `status=archived`, а не DELETE.

### Сценарий 5: Перевод сотрудника в другой отдел

**Запрос:** manager переводит Анну из Backend в Frontend (внутри той же компании).

**Что происходит:**

| Шаг | Таблица | Действие |
|---|---|---|
| 1 | `employees` | UPDATE: `department_id = 12` (было 11) |

**Проверка в сервисе:** новый `department_id` должен принадлежать **той же компании**, что `employee.company_id`. Иначе Анна окажется в компании «Ромашка», но в отделе компании «Лютик».

### Сценарий 6: Создание задачи

**Запрос:** Анна (manager проекта 200) создаёт задачу «Адаптив под мобилки» и назначает Олега.

**Что происходит:**

| Шаг | Таблица | Действие |
|---|---|---|
| 1 | `tasks` | INSERT: `project_id=200`, `title`, `assignee_id=102`, `author_id=101`, `status=todo`, `priority=low` |

**Проверка в сервисе:**
- `author_id` = `current_user.employee.id` (из JWT).
- `assignee_id` — должен быть `employee` **той же компании**, что проект.
- `parent_id` (если передан) — задача **того же проекта**.

---

## Итоговая статистика

| Таблица | Колонок | FK | Индексов | Уникальных | CHECK |
|---|---|---|---|---|---|
| `users` | 6 | 0 | 1 (email) | 1 (email) | 1 |
| `companies` | 6 | 1 | 0 | 0 | 0 |
| `departments` | 5 | 2 | 1 | 0 | 0 |
| `employees` | 10 | 3 | 1 (user_id) | 1 (user_id) | 0 |
| `projects` | 8 | 2 | 1 (company_id) | 0 | 0 |
| `project_types` | 5 | 1 | 0 | 0 | 0 |
| `project_members` | 5 | 2 | 0 | 1 (project+employee) | 0 |
| `tasks` | 10 | 4 | 1 (составной) | 0 | 0 |
| **Итого** | **55** | **15** | **5** | **3** | **1** |

---

## Что НЕ входит в MVP (на будущее)

| Модуль | Таблицы | Зачем потом |
|---|---|---|
| RBAC | `roles`, `permissions`, `user_roles` | Гибкие права вместо enum `role` |
| История переводов | `employments` | Все перемещения сотрудника между отделами/должностями |
| Должности | `positions` | Справочник должностей |
| CRM | `clients`, `contacts`, `deals`, `deal_stages` | Работа с клиентами |
| Документы | `attachments` | Файлы к задачам/проектам |
| Аудит | `audit_log` | Кто что когда менял |
| Уведомления | `notifications` | Колокольчик в UI |

Все эти модули **добавляются поверх** без переписывания текущих 8 таблиц — в MVP уже заложены точки расширения (`role` → потом FK на `roles`, `department_id` → потом история через `employments` и т.д.).