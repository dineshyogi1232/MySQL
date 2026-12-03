# MySQL Practice Schemas

Relational database design and SQL practice scripts.

| File | Contents |
|---|---|
| `Employee.sql` | `employee`, `employee_salary`, `hobby`, `employee_hobby`: one-to-many and many-to-many modelling |
| `Job.sql` | `job`, `country`, `department`, `employee`: foreign-key relationships and joins |

Each script creates its own tables and includes practice queries.

## Run
```bash
mysql -u root -p < Employee.sql
mysql -u root -p < Job.sql
```

## Topics practised
`CREATE DATABASE/TABLE` · primary & foreign keys · `AUTO_INCREMENT` · joins · aggregate queries · many-to-many mapping tables
