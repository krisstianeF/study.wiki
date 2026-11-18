[Bash Review](https://www.freecodecamp.org/learn/relational-databases-v9/review-bash-commands/review-bash-commands)


- [Bash Scripting](#bash-scripting)
  - [Script Files](#script-files)
  - [Variables](#variables)
  - [Script Arguments](#script-arguments)
  - [Conditionals — `[[ ]]`](#conditionals---)
  - [Arithmetic — `(( ))`](#arithmetic---)
  - [Control Flow — `if / elif / else`](#control-flow--if--elif--else)
  - [Loops](#loops)
  - [Arrays](#arrays)
  - [Functions](#functions)
  - [Environment Variables](#environment-variables)
- [Bash and SQL](#bash-and-sql)
    - [psql flags](#psql-flags)
  - [Usage](#usage)
- [Nano](#nano)


## Bash Scripting

[Bash Scripting Review](https://www.freecodecamp.org/learn/relational-databases-v9/review-bash-scripting/review-bash-scripting)

1. First type to the terminal:
    ```bash
    chmod +x file.sh
    ```
2. `file.sh` first line:
    ```bash
    #!/bin/bash
    ```

```bash
# comment text

: '
multi-line 
comment
'
```

Master script pattern (sequential automation):
```bash
#!/bin/bash
./setup.sh
./processing.sh
./cleanup.sh
```

### Script Files

| Method | Notes |
|---|---|
| `bash f.sh` | Run with bash |
| `sh f.sh` | Run with sh |
| `./f.sh` | Direct execute (needs `+x`) |
| `source f.sh` / `. f.sh` | Run in current shell (vars persist) |

| Permissions | Meaning |
|---|---|
| `-rwxr-xr-x` | Type + 3×(`rwx`) |
| `r` / `w` / `x` | Read / write / execute |
| `chmod +x f.sh` | Add execute for all |
| `chmod 755 f.sh` | Owner rwx, others rx |
| `chmod u+x f.sh` | Add execute for owner |


### Variables

| Detail | Rule |
|---|---|
| `NAME=value` | Assign |
| `NAME="hello world"` | Spaces in value |
| `$NAME` or `${NAME}` | Usage |
| Literal: `'$NAME'` | Single quotes |
| Interpolation: `"$NAME"` | Double quotes |
| `export NAME=value` | Export to child |
| `readonly NAME` | Read-only |
| `unset NAME` | Unset |
| `${VAR:-default}` | Default value |
| `${VAR:=default}` | Assign if empty |

| input | Purpose |
|---|---|
| `read VAR` | Read one line into `VAR` |
| `read -p "Prompt: " VAR` | Prompt + read |
| `read -a ARR` | Read into array |

| output | Purpose |
|---|---|
| `echo $X` | Print |
| `echo -e "...\n..."` | Enable escapes (`\n`, `\t`) |
| `echo "Line1\nLine2"` | Literal `\n` (no `-e`) |
| `echo ""` | Empty line |
| `printf "%s\n" x` | Formatted output |


### Script Arguments

| Var | Meaning |
|---|---|
| `$0` | Script name |
| `$1`, `$2`, … | Positional args |
| `$#` | Number of args |
| `$*` | All args (single word) |
| `$@` | All args (separate quoted strings) |
| `$?` | Exit status of last command |
| `$$` | Current shell PID |
| `$!` | PID of last background command |


### Conditionals — `[[ ]]`

| Group | Operators |
|---|---|
| String | `==` `!=` `<` `>` |
| Numeric | `-eq` `-ne` `-lt` `-le` `-gt` `-ge` |
| Logical | `&&` `\|\|` `!` |
| File | `-e` exists · `-f` file · `-d` dir · `-r` readable · `-w` writable · `-x` executable · `-s` size > 0 |
| Regex | `=~ pattern` (don't quote the pattern) |
| Empty var | `[[ ! $var ]]` / `[[ -z $var ]]` |
| Non-empty | `[[ -n $var ]]` |


### Arithmetic — `(( ))`

| Group | Operators |
|---|---|
| Arithmetic | `+ - * / % **` |
| Assign | `= += -= *= /= %=` |
| Inc / Dec | `++x x++ --x x--` |
| Compare | `== != < <= > >=` |
| Logical | `&& \|\| !` |
| Bitwise | `& \| ^ ~ << >>` |
| Ternary | `cond ? a : b` |
| Capture result | `result=$(( expr ))` |

> No `$` needed for variables **inside** `(( ))`. Exit status: `0` if result ≠ 0.


### Control Flow — `if / elif / else`

| Syntax | Notes |
|---|---|
| `if [[ CONDITION ]] then STATEMENTS fi` | One-liner form |
| `if [[ CONDITION ]] then STATEMENTS elif [[ CONDITION ]] then STATEMENTS else STATEMENTS fi` | Full chain |
| `case $VARIABLE in pat1) ;; *) ;; esac` | Pattern matching |


### Loops

| Loop | Syntax |
|---|---|
| While | `while [[ CONDITION ]] do STATEMENTS done` |
| Until | `until [[ CONDITION ]] do STATEMENTS done` |
| For-in (list) | `for x in a b c; do ...; done` |
| For (C-style) | `for (( i=0; i<n; i++ )); do ...; done` |
| For (range) | `for i in {1..5}; do ...; done` |
| Break / Continue | `break` / `continue` |


### Arrays

| Operation | Syntax |
|---|---|
| Create | `ARR=("a" "b" "c")` |
| Element | `${ARR[0]}` (0-based) |
| All (splits words) | `${ARR[@]}` |
| All (single word) | `${ARR[*]}` |
| Count | `${#ARR[@]}` |
| Index list | `${!ARR[@]}` |
| Append | `ARR+=("d")` |
| Iterate | `for x in "${ARR[@]}"; do ...; done` |
| Inspect | `declare -p ARR` |

> Missing index → empty string (no error).


### Functions

| Item | Syntax |
|---|---|
| Define | `name() { ... }` |
| Call | `name` / `name arg1 arg2` |
| Args inside | `$1`, `$2`, `$@`, `$#` |
| Return status | `return N` (`0` = ok) |
| Return value | `echo ...` + `$(fn)` (capture) |
| Local var | `local x=1` |


### Environment Variables

| Var | Meaning |
|---|---|
| `$HOME` | Home directory |
| `$PATH` | Executable search path |
| `$LANG` | Locale |
| `$USER` | Current user |
| `$PWD` | Current directory |
| `$RANDOM` | Random number |
| `printenv` | List all env vars |
| `declare -p` | List all shell vars |
| `declare -p VAR` | Inspect one var |

| RANDOM | Meaning |
|---|---|
| `$RANDOM` | 0 – 32767 |
| `$(( RANDOM % N ))` | 0 – N-1 |
| `$(( RANDOM % N + 1 ))` | 1 – N |
| Random array item | `${ARR[$(( RANDOM % ${#ARR[@]} ))]}` |



## Bash and SQL

```bash
psql --username=freecodecamp --dbname=postgres
```

```sql
CREATE DATABASE database_name;
```
```bash
psql -U postgres < database.sql
```
- `\c database_name` connect to database
- `\l` lists all databases in the PostgreSQL instance
- `\d` lists all tables in the current database
- `\d table_name` displays the schema/structure of a table
- `\q` exits the PostgreSQL client

```bash
pg_dump -cC --inserts -U freecodecamp salon > salon.sql
```

#### psql flags

| Flag | Meaning |
| :--- | :--- |
| `-t` | **tuples only** — no headers/footers |
| `-A` | **unaligned** — raw text, no padding |
| `-F","` | **field separator** — split columns by `,` |
| `-q` | quiet |
| `-X` | ignore `.psqlrc` |
| `-v ON_ERROR_STOP=1` | exit on first SQL error |

| Element | Role |
| :--- | :--- |
| `IFS=","` | field separator for `read` |
| `read -r name major` | assign each field to a var (`-r` = no backslash escaping) |
| `< <(...)` | process substitution — loop runs in **current** shell (vars survive) |
| `\| while …` | pipe form — loop runs in **subshell** (vars lost) |

### Usage

|  |  |
| :--- | :--- |
| `echo $($PSQL "<SQL_query>")` | writes the result of SQL query in terminal |

```bash
PSQL="psql -X --username=your_username --dbname=your_db_name --no-align --tuples-only -c"
echo $($PSQL "TRUNCATE students, majors, courses, majors_courses")

cat file.csv | while IFS="," read VARIABLE_1 VARIABLE_2
```


## Nano

 Open (and create if not exist) the file:
```bash
nano filename
```
|  |  |
|--|--|
`ctrl` + `k` | clear the line you on
`ctrl` + `x` | exit
`ctrl` + `o` then `enter` | save file

```
^G Help   ^O Write Out    ^F Where Is   ^K Cut      ^T Execute  ^C Location     M-U Undo    M-A Set Mark    M-] To Bracket    M-B Previous
^X Exit   ^R Read File    ^\ Replace    ^U Paste    ^J Justify  ^/ Go To Line   M-E Redo    M-6 Copy        ^B Where Was      M-F Next
```

