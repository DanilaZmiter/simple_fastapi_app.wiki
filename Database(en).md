# Database Schema: Company Management System (MVP)

> 8 tables, all relationships, sample data. For project documentation and migration checks.

## Table of Contents

1. [Relationship Map](#relationship-map)
2. [users](#1-users)
3. [companies](#2-companies)
4. [departments](#3-departments)
5. [employees](#4-employees)
6. [projects](#5-projects)
7. [project_types](#6-project_types)
8. [project_members](#7-project_members)
9. [tasks](#8-tasks)
10. [Enums](#enums)
11. [Creation Order](#table-creation-order)
12. [Scenarios and Data](#scenarios-and-data)

---

## Relationship Map

```
users (1) ────1:1──── (1) employees
                        │
                        ├─N:1── companies
                        ├─N:1── departments (nullable)
                        ├─1:N── projects (as manager)
                        ├─1:N── project_members
                        ├─1:N── tasks (as assignee)
                        └─1:N── tasks (as author)

companies (1) ──1:N── departments (self-tree via parent_id)
companies (1) ──1:N── projects
companies (1) ──1:N── employees

projects (1) ──1:1── project_types
projects (1) ──1:N── project_members
projects (1) ──1:N── tasks
projects (1) ──N:1── employees (manager, nullable)

projects (M) ──N:M── employees   (via project_members)
tasks    (M) ──N:M── employees   (assignee + author, two FKs)

tasks (1) ──1:N── tasks (self-tree via parent_id)
departments (1) ──1:N── departments (self-tree via parent_id)
```

---

## 1. `users`

> Authentication only. Personal data lives in `employees`.

### Columns

| Field | Type | Constraints | Relationship |
|---|---|---|---|
| `id` | `int` | PK, autoincrement | — |
| `email` | `varchar(255)` | NOT NULL, UNIQUE, INDEX | — |
| `hashed_password` | `varchar` | NOT NULL | — |
| `is_active` | `bool` | NOT NULL, default `true` | — |
| `created_at` | `datetime` | NOT NULL, default `now()` | — |
| `updated_at` | `datetime` | NOT NULL, default `now()`, onupdate | — |

### CHECK constraints

| Name | Condition |
|---|---|
| `check_email_length` | `length(email) > 9` |

### Sample data

| id | email | hashed_password | is_active | created_at |
|---|---|---|---|---|
| 1 | `ivan@company.ru` | `$2b$12$abc...` | `true` | `2026-01-10 09:00:00` |
| 2 | `anna@company.ru` | `$2b$12$def...` | `true` | `2026-01-10 09:05:00` |
| 3 | `petr@company.ru` | `$2b$12$ghi...` | `false` | `2026-01-10 09:10:00` |

> `petr` — registered but not activated yet (hasn't joined a company).

---

## 2. `companies`

### Columns

| Field | Type | Constraints | Relationship |
|---|---|---|---|
| `id` | `int` | PK | — |
| `name` | `varchar(120)` | NOT NULL | — |
| `description` | `varchar(1000)` | NULL | — |
| `type` | `enum(CompanyTypes)` | NOT NULL | — |
| `owner_id` | `int` | NOT NULL, FK → `users.id` (RESTRICT) | N:1 → `users` |
| `created_at` | `datetime` | NOT NULL | — |
| `updated_at` | `datetime` | NOT NULL | — |

### Sample data

| id | name | description | type | owner_id |
|---|---|---|---|---|
| 1 | `Romashka` | `Web development studio` | `llc` | 1 |
| 2 | `Lyutik` | NULL | `ip` | 2 |

> `owner_id` is an FK to `users`, not `employees`. Why? The owner is an **account**, and it exists before becoming an employee. The first `employee` is created with `role=OWNER` **and** `company.owner_id` points to the same `user`.

---

## 3. `departments`

> Department tree within a company. `parent_id` → self-FK.

### Columns

| Field | Type | Constraints | Relationship |
|---|---|---|---|
| `id` | `int` | PK | — |
| `company_id` | `int` | NOT NULL, FK → `companies.id` (CASCADE), INDEX | N:1 → `companies` |
| `name` | `varchar(120)` | NOT NULL | — |
| `parent_id` | `int` | NULL, FK → `departments.id` (SET NULL) | self N:1 |
| `created_at` | `datetime` | NOT NULL | — |
| `updated_at` | `datetime` | NOT NULL | — |

### Sample data (company "Romashka", `company_id=1`)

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

### Sample data (company "Lyutik", `company_id=2`)

| id | company_id | name | parent_id |
|---|---|---|---|
| 20 | 2 | `Engineering` | NULL |
| 21 | 2 | `QA` | 20 |

> **Important:** `department.company_id` and `parent.company_id` must match. This is **not enforced at the DB level** — validated in the service layer on create/move.

---

## 4. `employees`

> User membership in a company + employee profile. 1:1 with `users`.

### Columns

| Field | Type | Constraints | Relationship |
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

### Sample data

| id | user_id | company_id | department_id | first_name | last_name | role | hired_at | fired_at |
|---|---|---|---|---|---|---|---|---|
| 100 | 1 | 1 | NULL | `Ivan` | `Petrov` | `owner` | `2026-01-10` | NULL |
| 101 | 2 | 1 | 11 | `Anna` | `Sidorova` | `manager` | `2026-01-15` | NULL |
| 102 | 4 | 1 | 12 | `Oleg` | `Kuznetsov` | `employee` | `2026-02-01` | NULL |
| 103 | 5 | 2 | 20 | `Maria` | `Ivanova` | `owner` | `2026-01-20` | NULL |
| 104 | 6 | 1 | 13 | `Petr` | `Smirnov` | `employee` | `2024-03-01` | `2025-12-31` |

> **`fired_at` not NULL** — a fired employee. Not deleted from the DB (history), but `fired_at` is set. Active employees have `fired_at IS NULL`.
>
> **`department_id=NULL`** for the owner — they're not tied to a department, which is fine.
>
> **One `user` — one `employee`** (UNIQUE on `user_id`). If Ivan later wants to work for two companies, we'll drop UNIQUE and add `UniqueConstraint(user_id, company_id)`.

---

## 5. `projects`

### Columns

| Field | Type | Constraints | Relationship |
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

### Sample data

| id | company_id | name | status | manager_id | start_date | end_date |
|---|---|---|---|---|---|---|
| 200 | 1 | `Landing page for client` | `active` | 101 | `2026-02-01` | `2026-03-15` |
| 201 | 1 | `Mobile app` | `draft` | NULL | NULL | NULL |
| 202 | 1 | `CRM refactoring` | `on_hold` | 101 | `2026-01-15` | `2026-04-01` |
| 203 | 1 | `Old project` | `archived` | NULL | `2024-01-01` | `2024-12-31` |
| 204 | 2 | `Company website` | `active` | 103 | `2026-02-10` | NULL |

> **`manager_id=NULL`** — project created, manager not assigned yet. Or the manager resigned (`SET NULL`).
>
> **`start_date/end_date=NULL`** — project is just an idea, no dates yet.
>
> **`status=archived`** — old project, not deleted (for history).

---

## 6. `project_types`

> 1:1 with `projects`. Project classification across 4 axes. Separate table rather than columns in `projects`, because not every project has a type (nullable table).

### Columns

| Field | Type | Constraints | Relationship |
|---|---|---|---|
| `project_id` | `int` | **PK**, FK → `projects.id` (CASCADE) | 1:1 → `projects` |
| `business_type` | `enum(ProjectBusinessType)` | NOT NULL | — |
| `direction_type` | `enum(ProjectDirection)` | NOT NULL | — |
| `lifecycle_type` | `enum(ProjectLifeCycle)` | NOT NULL | — |
| `difficulty_type` | `enum(ProjectDifficulty)` | NOT NULL | — |

> **No `id`** — `project_id` is itself the PK. No `created_at/updated_at` — this is a lookup table created alongside the project.

### Sample data

| project_id | business_type | direction_type | lifecycle_type | difficulty_type |
|---|---|---|---|---|
| 200 | `client` | `web` | `short_term` | `medium` |
| 201 | `internal` | `mobile` | `long_term` | `high` |
| 202 | `internal` | `backend` | `long_term` | `high` |

> Project 203 (`archived`) and 204 have **no row** in `project_types`. That's fine: the 1:1 is optional.

---

## 7. `project_members`

> M:N between `projects` and `employees` + role in project.

### Columns

| Field | Type | Constraints | Relationship |
|---|---|---|---|
| `id` | `int` | PK | — |
| `project_id` | `int` | NOT NULL, FK → `projects.id` (CASCADE) | N:1 → `projects` |
| `employee_id` | `int` | NOT NULL, FK → `employees.id` (CASCADE) | N:1 → `employees` |
| `role_in_project` | `varchar(80)` | NULL | — |
| `created_at` | `datetime` | NOT NULL | — |
| `updated_at` | `datetime` | NOT NULL | — |

### Uniqueness

| Name | Columns |
|---|---|
| `uq_project_member` | `(project_id, employee_id)` |

### Sample data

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

> **Oleg (102)** participates in two projects (200, 201) — M:N in action.
>
> **Project role** ≠ **company role**. Anna has `role=manager` in the company and `role_in_project=manager` in projects 200 and 201. Oleg has `role=employee` in the company and `role_in_project=frontend` in projects.

---

## 8. `tasks`

### Columns

| Field | Type | Constraints | Relationship |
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

### Indexes

| Name | Columns | Purpose |
|---|---|---|
| `ix_task_project_status` | `(project_id, status)` | "all open tasks of a project" |

### Sample data (project 200 "Landing page")

| id | project_id | title | status | priority | assignee_id | author_id | parent_id | due_date |
|---|---|---|---|---|---|---|---|---|
| 400 | 200 | `Build the main page` | `in_progress` | `high` | 102 | 101 | NULL | `2026-02-20` |
| 401 | 200 | `Build the lead form` | `todo` | `medium` | 102 | 101 | 400 | `2026-02-22` |
| 402 | 200 | `Mobile adaptation` | `todo` | `low` | NULL | 101 | 400 | `2026-02-25` |
| 403 | 200 | `Write API for the form` | `review` | `high` | 105 | 101 | NULL | `2026-02-18` |
| 404 | 200 | `Test the form` | `done` | `medium` | 106 | 101 | 403 | `2026-02-19` |
| 405 | 200 | `Landing design` | `done` | `high` | NULL | 101 | NULL | `2026-02-05` |

### Task tree

```
Build the main page (400)
├── Build the lead form (401)
└── Mobile adaptation (402)

Write API for the form (403)
└── Test the form (404)

Landing design (405)
```

> **`assignee_id=NULL`** for 402 and 405 — task exists, no assignee.
>
> **`parent_id`** — subtasks. Deleting 400 cascades to 401 and 402.
>
> **`author_id`** — always present (RESTRICT). You cannot delete `employee` 101 while they have tasks as author. Reassign/delete tasks first.
>
> **`status=done`** for 404, but `priority=medium` — priority doesn't change after completion. Fine.

---

## Enums

### `CompanyTypes`

| Value | Description |
|---|---|
| `llc` | Limited liability company |
| `ip` | Sole proprietorship |
| `jsc` | Joint-stock company |

### `EmployeeRoles`

| Value | Description |
|---|---|
| `owner` | Company owner |
| `admin` | Administrator |
| `manager` | Manager |
| `employee` | Regular employee |

### `ProjectStatus`

| Value | Description |
|---|---|
| `draft` | Draft, not started yet |
| `active` | In progress |
| `on_hold` | Paused |
| `completed` | Completed |
| `archived` | Archived |

### `ProjectBusinessType`

| Value | Description |
|---|---|
| `client` | Client project |
| `internal` | Internal project |

### `ProjectDirection`

| Value | Description |
|---|---|
| `web` | Web |
| `mobile` | Mobile development |
| `backend` | Backend |
| `data` | Data/ML |

### `ProjectLifeCycle`

| Value | Description |
|---|---|
| `short_term` | Up to 3 months |
| `long_term` | More than 3 months |

### `ProjectDifficulty`

| Value | Description |
|---|---|
| `low` | Low |
| `medium` | Medium |
| `high` | High |

### `TaskStatus`

| Value | Description |
|---|---|
| `todo` | To do |
| `in_progress` | In progress |
| `review` | Under review |
| `done` | Done |
| `cancelled` | Cancelled |

### `TaskPriority`

| Value | Description |
|---|---|
| `low` | Low |
| `medium` | Medium |
| `high` | High |
| `urgent` | Urgent |

---

## Table Creation Order

> For Alembic — strictly in this order. For `create_all` SQLAlchemy handles it.

| # | Table | Depends on |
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

## Scenarios and Data

### Scenario 1: Company registration

**Request:** a user signs up and creates a company.

**What happens in the DB (in one transaction):**

| Step | Table | Action |
|---|---|---|
| 1 | `users` | INSERT: `email`, `hashed_password`, `is_active=true` |
| 2 | `companies` | INSERT: `name`, `type`, `owner_id = user.id` |
| 3 | `employees` | INSERT: `user_id`, `company_id`, `first_name`, `last_name`, `role=OWNER` |

**Result:** 1 row in `users`, 1 in `companies`, 1 in `employees` with `role=owner`.

**Invariant check:** `companies.owner_id == employees.user_id` for `role=owner`. This is **not enforced at the DB level** — only in the service layer.

### Scenario 2: Adding an employee

**Request:** owner invites an employee by email.

**What happens:**

| Step | Table | Action |
|---|---|---|
| 1 | `users` | INSERT (if email is new): `is_active=false` (awaiting confirmation) |
| 2 | `employees` | INSERT: `role=employee`, `department_id=NULL` |

**Result:** a new `employee` with `role=employee`. Later the owner can:
- Assign a department (`UPDATE employees SET department_id = ...`)
- Promote (`UPDATE employees SET role = 'manager'`)
- Add to a project (`INSERT project_members`)

### Scenario 3: Firing an employee

**Request:** owner fires an employee.

**What happens:**

| Step | Table | Action |
|---|---|---|
| 1 | `employees` | UPDATE: `fired_at = today` |
| 2 | `project_members` | DELETE: remove from projects (or keep for history) |
| 3 | `tasks` | UPDATE: `assignee_id = NULL` for their tasks (automatic, `SET NULL`) |

**Result:** the `employee` stays in the DB (history), but `fired_at` is not NULL. Tasks where they were the assignee — no assignee. Tasks where they are the author — **cannot be deleted** (RESTRICT), you must first reassign the author or delete the tasks.

### Scenario 4: Deleting a project

**Request:** owner deletes a project.

**What happens (cascade):**

| Step | Table | Action |
|---|---|---|
| 1 | `projects` | DELETE: `id = 200` |
| 2 | `project_types` | DELETE: `project_id = 200` (CASCADE) |
| 3 | `project_members` | DELETE: `project_id = 200` (CASCADE) |
| 4 | `tasks` | DELETE: `project_id = 200` (CASCADE) |

**Result:** the project and all its content are gone. If you need history — use `status=archived` instead of DELETE.

### Scenario 5: Moving an employee to another department

**Request:** manager moves Anna from Backend to Frontend (within the same company).

**What happens:**

| Step | Table | Action |
|---|---|---|
| 1 | `employees` | UPDATE: `department_id = 12` (was 11) |

**Service-layer check:** the new `department_id` must belong to the **same company** as `employee.company_id`. Otherwise Anna ends up in company "Romashka" but in a department from "Lyutik".

### Scenario 6: Creating a task

**Request:** Anna (manager of project 200) creates a task "Mobile adaptation" and assigns it to Oleg.

**What happens:**

| Step | Table | Action |
|---|---|---|
| 1 | `tasks` | INSERT: `project_id=200`, `title`, `assignee_id=102`, `author_id=101`, `status=todo`, `priority=low` |

**Service-layer checks:**
- `author_id` = `current_user.employee.id` (from JWT).
- `assignee_id` — must be an `employee` of the **same company** as the project.
- `parent_id` (if provided) — must be a task of the **same project**.

---

## Summary Statistics

| Table | Columns | FKs | Indexes | Unique | CHECK |
|---|---|---|---|---|---|
| `users` | 6 | 0 | 1 (email) | 1 (email) | 1 |
| `companies` | 6 | 1 | 0 | 0 | 0 |
| `departments` | 5 | 2 | 1 | 0 | 0 |
| `employees` | 10 | 3 | 1 (user_id) | 1 (user_id) | 0 |
| `projects` | 8 | 2 | 1 (company_id) | 0 | 0 |
| `project_types` | 5 | 1 | 0 | 0 | 0 |
| `project_members` | 5 | 2 | 0 | 1 (project+employee) | 0 |
| `tasks` | 10 | 4 | 1 (composite) | 0 | 0 |
| **Total** | **55** | **15** | **5** | **3** | **1** |

---

## Not in MVP (future)

| Module | Tables | Why later |
|---|---|---|
| RBAC | `roles`, `permissions`, `user_roles` | Flexible permissions instead of `role` enum |
| Employment history | `employments` | All moves between departments/positions |
| Positions | `positions` | Position directory |
| CRM | `clients`, `contacts`, `deals`, `deal_stages` | Client management |
| Attachments | `attachments` | Files for tasks/projects |
| Audit | `audit_log` | Who changed what and when |
| Notifications | `notifications` | Bell icon in the UI |

All these modules are **added on top** without rewriting the current 8 tables — the MVP already includes extension points (`role` → later FK to `roles`, `department_id` → later history via `employments`, etc.).