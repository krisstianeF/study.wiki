Relational Databases: Organize data into related tables made of rows and columns. Each row represents a record, and each column represents an attribute of the data.

SQL - Structured Query Language

[SQL Review](https://www.freecodecamp.org/learn/relational-databases-v9/review-sql-and-postgresql/review-sql-and-postgresql)

- [SQL Commands](#sql-commands)
- [Data types](#data-types)
- [Relationships](#relationships)
- [JOIN Operations](#join-operations)
- [Normal Forms](#normal-forms)


## SQL Commands

| Command | Usage | Description |
| --- | --- | --- |
| `CREATE TABLE` | `CREATE TABLE table_name (id INT PRIMARY KEY, ...);` | Create a new table |
| `ALTER TABLE` | `ALTER TABLE table_name ADD COLUMN c INT;` | Modify table structure |
| `INSERT INTO` | `INSERT INTO table_name (a, b) VALUES (1, 2);` | Add new rows |
| `UPDATE` | `UPDATE table_name SET col = 1 WHERE id = 2;` | Modify existing rows |
| `DELETE` | `DELETE FROM table_name WHERE id = 2;` | Remove rows |
| `DROP TABLE` | `DROP TABLE table_name;` | Delete table and its data |
| `TRUNCATE` | `TRUNCATE TABLE table_name;` | Delete all rows (faster than DELETE) |
| `CREATE INDEX` | `CREATE INDEX idx ON table_name (col);` | Speed up lookups on a column |
| `CREATE VIEW` | `CREATE VIEW v AS SELECT ...;` | Save a query as a virtual table |

| Command | Usage | Description |
| --- | --- | --- |
| `SELECT` | `SELECT col1, col2 FROM table;` | Retrieve data from a table |
| `SELECT *` | `SELECT * FROM table;` | Select all columns |
| `DISTINCT` | `SELECT DISTINCT col FROM table;` | Return unique values only |
| `FROM` | `SELECT * FROM table;` | Specify the source table |
| `WHERE` | `SELECT * FROM t WHERE col = 1;` | Filter rows by condition |
| `AND` / `OR` | `WHERE a = 1 AND b = 2` | Combine multiple conditions |
| `LIKE` / `NOT LIKE` | `WHERE name LIKE 'A%';` | Pattern matching (`%` = any, `_` = one char) |
| `ILIKE` / `NOT ILIKE` |  | ignore the case of letters |
| `IN` | `WHERE id IN (1, 2, 3);` | Match any value in a list |
| `BETWEEN` | `WHERE age BETWEEN 18 AND 30;` | Match a range (inclusive) |
| `IS NULL` | `WHERE col IS NULL;` | Check for NULL values |
| `ORDER BY` | `ORDER BY col ASC\|DESC;` | Sort results |
| `LIMIT` | `LIMIT 10;` | Restrict number of rows returned |
| `OFFSET` | `LIMIT 10 OFFSET 20;` | Skip N rows |
| `GROUP BY` | `GROUP BY col;` | Group rows for aggregation |
| `HAVING` | `HAVING COUNT(*) > 5;` | Filter groups (like WHERE for aggregates) |

| Command | Usage | Description |
| --- | --- | --- |
| `JOIN` | `A JOIN B ON A.id = B.id;` | Inner join: matching rows only |
| `LEFT JOIN` | `A LEFT JOIN B ON ...;` | All rows of A + matches from B |
| `RIGHT JOIN` | `A RIGHT JOIN B ON ...;` | All rows of B + matches from A |
| `FULL JOIN` | `A FULL JOIN B ON ...;` | All rows from both tables |
| `CROSS JOIN` | `A CROSS JOIN B;` | Cartesian product |

| Command | Usage | Description |
| --- | --- | --- |
| `UNION` | `SELECT ... UNION SELECT ...;` | Combine results (removes duplicates) |
| `UNION ALL` | `SELECT ... UNION ALL SELECT ...;` | Combine results (keeps duplicates) |
| `AS` | `SELECT col AS alias;` | Rename column/table (alias) |
| `CASE` | `CASE WHEN x THEN y ELSE z END;` | Conditional logic in queries |


| Command | Usage | Description |
| --- | --- | --- |
| `PRIMARY KEY` | `id INT PRIMARY KEY` | Unique identifier for each row |
| `FOREIGN KEY` | `FOREIGN KEY (x) REFERENCES t(id)` | Enforce referential integrity |
| `NOT NULL` | `col INT NOT NULL` | Column cannot contain NULL |
| `UNIQUE` | `col INT UNIQUE` | All values must be distinct |
| `DEFAULT` | `col INT DEFAULT 0` | Default value when none provided |
| `COUNT` | `SELECT COUNT(*) FROM t;` | Count rows |
| `SUM` / `AVG` | `SELECT SUM(col), AVG(col) FROM t;` | Sum / average of numeric column |
| `MIN` / `MAX` | `SELECT MIN(col), MAX(col) FROM t;` | Smallest / largest value |
| `CEIL` / `ROUND` | `ROUND(<number_to_round>, <decimals_places>)` | to round numbers |
| `BEGIN` / `COMMIT` | `BEGIN; ...; COMMIT;` | Start / save a transaction |
| `ROLLBACK` | `ROLLBACK;` | Undo the current transaction |


## Data types

| Type | Example | Description |
| --- | --- | --- |
| `INT` / `INTEGER` | `age INT` | Whole number (usually 32-bit) |
| `BIGINT` | `id BIGINT` | Large whole number (64-bit) |
| `SMALLINT` | `qty SMALLINT` | Small whole number |
| `TINYINT` | `flag TINYINT` | Very small integer (MySQL; often used as boolean) |
| `DECIMAL(p,s)` / `NUMERIC` | `price DECIMAL(10,2)` | Exact fixed-point number; good for money |
| `FLOAT` / `REAL` / `DOUBLE` | `ratio FLOAT` | Approximate floating-point number |
| `CHAR(n)` | `code CHAR(2)` | Fixed-length string, padded with spaces |
| `VARCHAR(n)` | `name VARCHAR(100)` | Variable-length string with max length |
| `TEXT` | `body TEXT` | Large text; max size is DB-specific |
| `DATE` | `created DATE` | Date only (`YYYY-MM-DD`) |
| `TIME` | `start_time TIME` | Time only |
| `DATETIME` / `TIMESTAMP` | `created TIMESTAMP` | Date + time; `TIMESTAMP` is often timezone-aware |
| `BOOLEAN` / `BOOL` | `active BOOLEAN` | True/false; MySQL often stores as `TINYINT(1)` |
| `BLOB` / `BYTEA` | `file BLOB` | Binary data (images, files, etc.) |
| `JSON` / `JSONB` | `meta JSON` | JSON document; `JSONB` is PostgreSQL binary JSON |
| `UUID` | `id UUID` | Universally unique identifier |
| `ENUM` | `status ENUM('new','done')` | One value from a fixed list (MySQL) |
| Auto-increment ID | `id INT AUTO_INCREMENT` | MySQL style; PostgreSQL uses `SERIAL`, SQL Server uses `IDENTITY` |

Quick notes:
- Use `VARCHAR` for most strings; use `CHAR` only for fixed-length codes.
- Use `DECIMAL` for money, not `FLOAT`.
- `TIMESTAMP` vs `DATETIME` behavior differs by database.
- `TEXT`, `BLOB`, `JSON`, `UUID`, `ENUM` are not fully portable across all DBMSs.

## Relationships

| Relationship | Short description |
| --- | --- |
| `one-to-one` | Each row in table A matches at most one row in table B, and vice versa. Often implemented with a unique foreign key. |
| `one-to-many` | One row in A can relate to many rows in B, but each B row relates to only one A row. Foreign key is on the “many” side. |
| `many-to-one` | The inverse view of one-to-many: many rows in A relate to one row in B. |
| `many-to-many` | Many rows in A can relate to many rows in B. Requires a junction/join table. |
| `self-referencing` | A table has a foreign key to itself, so rows relate to other rows in the same table (e.g., employee → manager, category → parent category). |

## JOIN Operations

| Join | Short description |
| --- | --- |
| `INNER JOIN` | Returns only rows that have matching values in both tables. |
| `FULL OUTER JOIN` | Returns all rows from both tables; unmatched rows are filled with `NULL`. |
| `LEFT OUTER JOIN` | Returns all rows from the left table plus matching rows from the right; unmatched right-side columns become `NULL`. |
| `RIGHT OUTER JOIN` | Returns all rows from the right table plus matching rows from the left; unmatched left-side columns become `NULL`. |
| `SELF JOIN` | Joins a table to itself using aliases, usually to compare rows within the same table. |
| `CROSS JOIN` | Returns the Cartesian product: every row from the first table paired with every row from the second table. |

Note: `OUTER` is optional in many DBMSs, so `LEFT JOIN` = `LEFT OUTER JOIN`, etc.

## Normal Forms

| Form | Requires | Rule | Example fix |
|---|---|---|---|
| **1NF** | — | Each cell has a **single atomic value**; each record unique (PK); row/column order irrelevant | Move multiple phone numbers from `students` into `student_phones` table |
| **2NF** | 1NF | **No partial dependencies** — every non-key attribute depends on the **entire composite PK** | Split `orders` into `order_header` + `order_items` |
| **3NF** | 2NF | **No transitive dependencies** — non-key attributes cannot depend on other non-key attributes | Move `city_postal_code` into a `cities` table |
| **BCNF** | 3NF | Every **determinant** (LHS of a functional dependency) must be a **superkey** | Decompose further if 3NF violated by candidate key |

> **Tip:** Aim for **3NF** — best balance of integrity and performance.
