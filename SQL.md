Relational Databases: Organize data into related tables made of rows and columns. Each row represents a record, and each column represents an attribute of the data.

[SQL Review](https://www.freecodecamp.org/learn/relational-databases-v9/review-sql-and-postgresql/review-sql-and-postgresql)


- [SQL](#sql)
  - [Relationships](#relationships)
  - [JOIN Operations](#join-operations)
- [Bash \& SQL](#bash--sql)
  - [Connecting](#connecting)
  - [psql Flags](#psql-flags)
  - [Running SQL — `-c` and `-f`](#running-sql---c-and--f)
  - [Running SQL — Heredoc / stdin](#running-sql--heredoc--stdin)
  - [Meta-Commands (`\...`)](#meta-commands-)
  - [Capturing Output](#capturing-output)
  - [Output Formatting](#output-formatting)
  - [Transactions in Scripts](#transactions-in-scripts)
  - [Variables \& Parameter Passing](#variables--parameter-passing)
  - [Error Handling \& Exit Codes](#error-handling--exit-codes)
  - [Backup \& Restore](#backup--restore)
  - [MySQL / MariaDB](#mysql--mariadb)
  - [SQLite](#sqlite)
  - [Common Patterns](#common-patterns)



## SQL

| Command | Usage | Description |
| --- | --- | --- |
| `SELECT` | `SELECT col1, col2 FROM table;` | Retrieve data from a table |
| `SELECT *` | `SELECT * FROM table;` | Select all columns |
| `DISTINCT` | `SELECT DISTINCT col FROM table;` | Return unique values only |
| `FROM` | `SELECT * FROM table;` | Specify the source table |
| `WHERE` | `SELECT * FROM t WHERE col = 1;` | Filter rows by condition |
| `AND` / `OR` | `WHERE a = 1 AND b = 2` | Combine multiple conditions |
| `LIKE` | `WHERE name LIKE 'A%';` | Pattern matching (`%` = any, `_` = one char) |
| `IN` | `WHERE id IN (1, 2, 3);` | Match any value in a list |
| `BETWEEN` | `WHERE age BETWEEN 18 AND 30;` | Match a range (inclusive) |
| `IS NULL` | `WHERE col IS NULL;` | Check for NULL values |
| `ORDER BY` | `ORDER BY col ASC\|DESC;` | Sort results |
| `LIMIT` | `LIMIT 10;` | Restrict number of rows returned |
| `OFFSET` | `LIMIT 10 OFFSET 20;` | Skip N rows |
| `GROUP BY` | `GROUP BY col;` | Group rows for aggregation |
| `HAVING` | `HAVING COUNT(*) > 5;` | Filter groups (like WHERE for aggregates) |
| `JOIN` | `A JOIN B ON A.id = B.id;` | Inner join: matching rows only |
| `LEFT JOIN` | `A LEFT JOIN B ON ...;` | All rows of A + matches from B |
| `RIGHT JOIN` | `A RIGHT JOIN B ON ...;` | All rows of B + matches from A |
| `FULL JOIN` | `A FULL JOIN B ON ...;` | All rows from both tables |
| `CROSS JOIN` | `A CROSS JOIN B;` | Cartesian product |
| `UNION` | `SELECT ... UNION SELECT ...;` | Combine results (removes duplicates) |
| `UNION ALL` | `SELECT ... UNION ALL SELECT ...;` | Combine results (keeps duplicates) |
| `AS` | `SELECT col AS alias;` | Rename column/table (alias) |
| `CASE` | `CASE WHEN x THEN y ELSE z END;` | Conditional logic in queries |
| `INSERT INTO` | `INSERT INTO t (a, b) VALUES (1, 2);` | Add new rows |
| `UPDATE` | `UPDATE t SET col = 1 WHERE id = 2;` | Modify existing rows |
| `DELETE` | `DELETE FROM t WHERE id = 2;` | Remove rows |
| `CREATE TABLE` | `CREATE TABLE t (id INT PRIMARY KEY, ...);` | Create a new table |
| `ALTER TABLE` | `ALTER TABLE t ADD COLUMN c INT;` | Modify table structure |
| `DROP TABLE` | `DROP TABLE t;` | Delete table and its data |
| `TRUNCATE` | `TRUNCATE TABLE t;` | Delete all rows (faster than DELETE) |
| `CREATE INDEX` | `CREATE INDEX idx ON t (col);` | Speed up lookups on a column |
| `CREATE VIEW` | `CREATE VIEW v AS SELECT ...;` | Save a query as a virtual table |
| `COUNT` | `SELECT COUNT(*) FROM t;` | Count rows |
| `SUM` / `AVG` | `SELECT SUM(col), AVG(col) FROM t;` | Sum / average of numeric column |
| `MIN` / `MAX` | `SELECT MIN(col), MAX(col) FROM t;` | Smallest / largest value |
| `PRIMARY KEY` | `id INT PRIMARY KEY` | Unique identifier for each row |
| `FOREIGN KEY` | `FOREIGN KEY (x) REFERENCES t(id)` | Enforce referential integrity |
| `NOT NULL` | `col INT NOT NULL` | Column cannot contain NULL |
| `UNIQUE` | `col INT UNIQUE` | All values must be distinct |
| `DEFAULT` | `col INT DEFAULT 0` | Default value when none provided |
| `BEGIN` / `COMMIT` | `BEGIN; ...; COMMIT;` | Start / save a transaction |
| `ROLLBACK` | `ROLLBACK;` | Undo the current transaction |


Here’s a short SQL data types cheat sheet. Exact names and behavior vary by DBMS (MySQL, PostgreSQL, SQL Server, SQLite, etc.).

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

### Relationships

| Relationship | Short description |
| --- | --- |
| `one-to-one` | Each row in table A matches at most one row in table B, and vice versa. Often implemented with a unique foreign key. |
| `one-to-many` | One row in A can relate to many rows in B, but each B row relates to only one A row. Foreign key is on the “many” side. |
| `many-to-one` | The inverse view of one-to-many: many rows in A relate to one row in B. |
| `many-to-many` | Many rows in A can relate to many rows in B. Requires a junction/join table. |
| `self-referencing` | A table has a foreign key to itself, so rows relate to other rows in the same table (e.g., employee → manager, category → parent category). |

### JOIN Operations

| Join | Short description |
| --- | --- |
| `INNER JOIN` | Returns only rows that have matching values in both tables. |
| `FULL OUTER JOIN` | Returns all rows from both tables; unmatched rows are filled with `NULL`. |
| `LEFT OUTER JOIN` | Returns all rows from the left table plus matching rows from the right; unmatched right-side columns become `NULL`. |
| `RIGHT OUTER JOIN` | Returns all rows from the right table plus matching rows from the left; unmatched left-side columns become `NULL`. |
| `SELF JOIN` | Joins a table to itself using aliases, usually to compare rows within the same table. |
| `CROSS JOIN` | Returns the Cartesian product: every row from the first table paired with every row from the second table. |

Note: `OUTER` is optional in many DBMSs, so `LEFT JOIN` = `LEFT OUTER JOIN`, etc.

## Bash & SQL

> Focus: running SQL from Bash scripts. Primary engine: **PostgreSQL / `psql`**; MySQL/MariaDB and SQLite variants listed where different.

.sh script to extract data from csv file:
```bash
PSQL="psql -X --username=freecodecamp --dbname=students --no-align --tuples-only -c"
echo $($PSQL "TRUNCATE students, majors, courses, majors_courses")
cat file.csv | while IFS="," read VARIABLE_1 VARIABLE_2

VARIABLE_1=$($PSQL " ... ")
```
---

### Connecting

| Engine | Command |
|---|---|
| PostgreSQL | `psql -U <user> -d <db> -h <host> -p 5432` |
| PostgreSQL (URI) | `psql "postgresql://user:pass@host:5432/db"` |
| MySQL | `mysql -u <user> -p<pass> -h <host> -P 3306 <db>` |
| SQLite | `sqlite3 <file.db>` |

| Connection var | Meaning (Postgres) |
|---|---|
| `PGUSER` / `PGDATABASE` | default user / DB |
| `PGHOST` / `PGPORT` | host / port |
| `PGPASSWORD` | password (⚠ insecure) |
| `~/.pgpass` | safer password file (chmod 600) |
| `.my.cnf` | MySQL credentials file |

Entering in PSQL terminal:
```bash
psql --username=<USER> --dbname=<DB>
```

---

### psql Flags

| Flag | Long | Purpose |
|---|---|---|
| `-U` | `--username` | user |
| `-d` | `--dbname` | database |
| `-h` | `--host` | host |
| `-p` | `--port` | port |
| `-W` | `--password` | force prompt |
| `-w` | `--no-password` | never prompt (fail if needed) |
| `-c` | `--command` | run one SQL string then exit |
| `-f` | `--file` | run SQL file then exit |
| `-q` | `--quiet` | quiet |
| `-t` | `--tuples-only` | no headers/footers |
| `-A` | `--no-align` | unaligned (script-friendly) |
| `-F` | `--field-separator` | set field separator (e.g. `,`) |
| `-R` | `--record-separator` | set record sep (e.g. `\n`) |
| `-v` | `--set` | set psql var (`-v x=val`) |
| `-1` | `--single-transaction` | wrap `-f` in one transaction |
| `-X` | | ignore `.psqlrc` |
| `-o` | `--output` | write output to file |
| `-l` | `--list` | list databases |
| `--on-error-stop` | | stop `-f` on first error |

> **For scripts, always add:** `-X -q -A -t -v ON_ERROR_STOP=1`

---

### Running SQL — `-c` and `-f`

| Goal | Command |
|---|---|
| One query | `psql -U u -d db -c "SELECT 1;"` |
| Many statements | `psql -U u -d db -c "stmt1; stmt2;"` |
| Run file | `psql -U u -d db -f schema.sql` |
| File, stop on error | `psql -X -v ON_ERROR_STOP=1 -f schema.sql` |
| File, single tx | `psql -X -1 -f migrate.sql` |
| No output | `psql ... -c "..." >/dev/null` |
| Quiet + strict | `psql -X -q -v ON_ERROR_STOP=1 -f f.sql` |

---

### Running SQL — Heredoc / stdin

| Pattern | Example |
|---|---|
| Heredoc | `psql -d db <<SQL`<br>`SELECT 1;`<br>`SQL` |
| Literal heredoc (no `$` expansion) | `psql -d db <<'SQL'` … `SQL` |
| Pipe from echo | `echo "SELECT 1;" \| psql -d db` |
| Pipe from file | `cat q.sql \| psql -d db` |
| Multi-line via `-c` | `psql -c "SELECT 1;" -c "SELECT 2;"` |

> Use `<<'SQL'` (quoted) when SQL contains `$`, backticks, or `\`.

---

### Meta-Commands (`\...`)

| Command | Purpose |
|---|---|
| `\q` | quit |
| `\c <db>` | connect to DB |
| `\l` | list DBs |
| `\dt` | list tables |
| `\d <t>` | describe table |
| `\dn` | list schemas |
| `\du` | list roles |
| `\df` | list functions |
| `\i file.sql` | include SQL file |
| `\copy` | client-side COPY (file on client) |
| `\set x val` | set psql var |
| `\echo text` | print |
| `\timing` | toggle timing |
| `\x` | toggle expanded output |
| `\o file` | redirect output |
| `\?` / `\h` | help (backslash / SQL) |

---

### Capturing Output

| Goal | Command |
|---|---|
| Assign to var | `n=$(psql -XAt -d db -c "SELECT count(*) FROM t;")` |
| CSV row | `psql -XAt -F',' -d db -c "SELECT id,name FROM t;"` |
| Line-by-line loop | `while IFS= read -r row; do ...; done < <(psql -XAt -d db -c "...")` |
| Quoted, split-safe | `psql ... \| while IFS=$'\t' read -r a b; do ...; done` |
| Multi-col, tabs | `psql -XAt -F$'\t' -d db -c "..."` |
| Check exit only | `if psql -Xq -c "SELECT 1;" >/dev/null 2>&1; then ...; fi` |

---

### Output Formatting

| Flag combo | Output |
|---|---|
| `-A -t -F','` | CSV, no headers |
| `-A -F'\t'` | TSV with headers |
| `--csv` (psql 12+) | proper CSV |
| `-H` | HTML table |
| `-t` | tuples only |
| `-x` | expanded |
| `\pset format csv` | set in-session |
| `\pset tuples_only on` | in-session |

```bash
psql --csv -c "COPY (SELECT * FROM t) TO STDOUT;" > out.csv
```

---

### Transactions in Scripts

| Pattern | Use |
|---|---|
| Wrap file | `psql -1 -f migrate.sql` |
| Explicit | `BEGIN; ... COMMIT;` in `-c` or heredoc |
| On error | `\set ON_ERROR_STOP on` + `-1` |
| Manual abort | `ROLLBACK;` |

```bash
psql -X -v ON_ERROR_STOP=1 -1 <<'SQL'
BEGIN;
UPDATE a SET x = x + 1 WHERE id = 1;
INSERT INTO log(msg) VALUES ('ok');
COMMIT;
SQL
```

---

### Variables & Parameter Passing

| Method | Example |
|---|---|
| psql var, `:name` | `psql -v name="O'Brien" -c "SELECT :'name';"` |
| psql var, raw | `psql -v n=42 -c "SELECT :n;"` |
| From shell | `psql -v id="$ID" -c "DELETE FROM t WHERE id = :id;"` |
| SAFE string quoting | `:'var'` (adds quotes + escapes) |
| Safe integer | `:var` (no quotes) |
| In-session | `\set n 42` then `:n` |
| Heredoc with shell | `psql <<SQL` … `$SHELL_VAR` … `SQL` (unquoted delimiter) |

> `:'var'` prevents SQL injection — always prefer it for user input.

---

### Error Handling & Exit Codes

| Set / flag | Effect |
|---|---|
| `-v ON_ERROR_STOP=1` | exit on first SQL error |
| `set -euo pipefail` | bash: exit on error / unset / pipe fail |
| `-1` | single transaction |
| `$?` | psql exit status (`0` ok, `1` SQL/conn error, `2` conn lost, `3` script error) |

```bash
set -euo pipefail
psql -X -q -v ON_ERROR_STOP=1 -1 -f schema.sql
```

---

### Backup & Restore

| Tool | Purpose |
|---|---|
| `pg_dump db > f.sql` | plain SQL dump |
| `pg_dump -Fc db > f.dump` | custom format (compressed) |
| `pg_dump -Fd db -f dir/` | directory format (parallel) |
| `pg_dump -t table db > t.sql` | one table |
| `pg_dump --schema-only db > schema.sql` | schema only |
| `pg_dump --data-only db > data.sql` | data only |
| `pg_restore -d db f.dump` | restore custom |
| `psql -d db -f f.sql` | restore plain |
| `pg_dumpall > all.sql` | all DBs + roles |

| MySQL | `mysqldump db > f.sql` · `mysql db < f.sql` |
| SQLite | `sqlite3 db .dump > f.sql` · `sqlite3 db < f.sql` |

---

### MySQL / MariaDB

| psql equivalent | MySQL |
|---|---|
| `psql -U u -d db` | `mysql -u u -p db` |
| `psql -c "SQL"` | `mysql -u u -p db -e "SQL"` |
| `psql -f file.sql` | `mysql -u u -p db < file.sql` |
| `-A -t -F','` | `-B -N --batch` (tab-separated) |
| `ON_ERROR_STOP=1` | `--force` off (default) / `--batch` |
| `pg_dump` | `mysqldump` |
| `pg_restore` | `mysql <` |

```bash
mysql -u "$USER" -p"$PASS" -h "$HOST" -B -N -e "SELECT id FROM t;" db
```

---

### SQLite

| Task | Command |
|---|---|
| Open | `sqlite3 db.sqlite` |
| One query | `sqlite3 db.sqlite "SELECT 1;"` |
| File | `sqlite3 db.sqlite < schema.sql` |
| CSV export | `sqlite3 -csv -header db.sqlite "SELECT * FROM t;"` |
| List-only | `sqlite3 -list -noheader db.sqlite "..."` |
| Dump | `sqlite3 db.sqlite .dump > backup.sql` |
| In-session | `.tables` `.schema t` `.headers on` `.mode csv` `.quit` |

---

### Common Patterns

| Pattern | Template |
|---|---|
| Test DB reachable | `pg_isready -h $H -p 5432 -U $U` |
| Wait until ready | `until pg_isready -q; do sleep 1; done` |
| Table exists? | `psql -XAt -c "SELECT to_regclass('public.t') IS NOT NULL;"` |
| Create DB if missing | `psql -XAt -c "SELECT 1 FROM pg_database WHERE datname='$DB'" \| grep -q 1 \|\| createdb "$DB"` |
| Loop rows | `psql -XAt -F$'\t' -d db -c "SELECT id,name FROM t" \| while IFS=$'\t' read -r id name; do echo "$id:$name"; done` |
| Insert per row | `psql -Xq -v ON_ERROR_STOP=1 -c "INSERT INTO t VALUES (:$1);"` (loop) |
| Run migration | `psql -X -1 -v ON_ERROR_STOP=1 -f migrate.sql` |
| Log to file | `psql ... 2>&1 \| tee run.log` |
| Health check | `psql -XAtc "SELECT 1" >/dev/null && echo OK \|\| echo FAIL` |

**Safe skeleton:**

```bash
#!/usr/bin/env bash
set -euo pipefail

DB_USER="${DB_USER:-freecodecamp}"
DB_NAME="${DB_NAME:-postgres}"
PSQL=(psql -X -q -v ON_ERROR_STOP=1 -U "$DB_USER" -d "$DB_NAME")

"${PSQL[@]}" -1 -f schema.sql

n=$("${PSQL[@]}" -At -c "SELECT count(*) FROM students;")
echo "rows: $n"
```