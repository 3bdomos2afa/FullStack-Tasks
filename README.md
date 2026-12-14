# Full-Stack Course - Database Tasks

> [Illustrated case study](https://github.com/3bdomos2afa/3bdomos2afa/blob/main/work/sql-server.md): what the project does, implementation choices and links into the source.

![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat) ![T--SQL](https://img.shields.io/badge/T--SQL-4479A1?style=flat) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

My solutions for the database tasks in a full-stack development course. Written in T-SQL for SQL Server.

## Contents

- `task2-1` - ER diagram for a company database (employees, departments, projects, dependents)
- `task2-3.sql` - builds the CompanyDB schema from that diagram
- `task3-1.sql` - query practice on a store database (filtering, sorting, grouping, TOP)
- `task3-2.sql` - CompanyDB schema with constraints and foreign keys

## Skills demonstrated

| Topic | Examples |
| :--- | :--- |
| Relational modeling | Departments, employees, projects and dependents |
| Data integrity | Primary keys, foreign keys, composite keys and referential constraints |
| Relationships | A self-referencing employee supervisor and a many-to-many employee/project junction table |
| Querying | `WHERE`, `LIKE`, `TOP`, `ORDER BY`, `GROUP BY`, `HAVING` and aggregate functions |

For the company schema, start with [`task2-3.sql`](task2-3.sql) or [`task3-2.sql`](task3-2.sql). For store queries, see [`task3-1.sql`](task3-1.sql).

## How to run

Open a .sql file in SQL Server Management Studio or Azure Data Studio and run it. Each script starts with `USE <database>` and creates its own tables.

## Schema preview

![Company database ER diagram](task2-1)

These are separate exercises, not a single migration. Run them against a disposable course database and review the selected database first.