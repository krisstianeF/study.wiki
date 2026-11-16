Bash stands for Bourne Again SHell, and is arguably the most common shell you will encounter in Unix-like environments. As such, it can be very beneficial to understand how to navigate this shell and use the common commands.

[Bash Review](https://www.freecodecamp.org/learn/relational-databases-v9/review-bash-commands/review-bash-commands)

- [CLI Shortcuts Reference](#cli-shortcuts-reference)
- [Bash commands](#bash-commands)
- [Options and Flags](#options-and-flags)
- [Creating project](#creating-project)
- [Bash Scripting](#bash-scripting)
  - [Basics](#basics)
  - [Variables](#variables)
  - [User Input \& Output](#user-input--output)
  - [Comments \& Help](#comments--help)
  - [Script Arguments](#script-arguments)
  - [Conditionals — `[[ ]]`](#conditionals---)
  - [Arithmetic — `(( ))`](#arithmetic---)
  - [Exit Status \& Command Chaining](#exit-status--command-chaining)
  - [Subshells \& Command Substitution](#subshells--command-substitution)
  - [Control Flow — `if / elif / else`](#control-flow--if--elif--else)
  - [Loops](#loops)
  - [Arrays](#arrays)
  - [Functions](#functions)
  - [Random Numbers](#random-numbers)
  - [Environment Variables](#environment-variables)
  - [File \& Command Inspection](#file--command-inspection)
  - [Script Files \& Execution](#script-files--execution)
  - [Permissions](#permissions)
  - [Script Structure](#script-structure)

## CLI Shortcuts Reference

| Action | Input | Availability or context |
| :--- | :--- | :--- |
| Move backward | `Up Arrow` | Linux, macOS, and PowerShell |
| Move forward | `Down Arrow` | Linux, macOS, and PowerShell |
| Complete a suggestion | `Tab` | Linux, macOS, and PowerShell (suggestions depend on the shell, the command you are typing, and your configuration) |
| Clear the terminal | `Control` + `L` | Linux, macOS, and PowerShell (PowerShell's `cls` command clears the screen the same way) |
| Stop a running process | `Control` + `C` | Linux, macOS, and PowerShell (in PowerShell this also copies text, and only interrupts a command when nothing is selected to copy) |
| Suspend the foreground process | `Control` + `Z` | Linux and macOS only, no PowerShell alternative (use `bg` to resume it in the background or `fg` to resume it in the foreground) |
| Rerun the previous command | `!!` | Linux and macOS only, no PowerShell alternative |

## Bash commands

| Command | Description | Example / Flags |
| :--- | :--- | :--- |
| `pwd` | Prints the current working directory. | `pwd` |
| `cd` | Changes the current directory. | `cd /path` (absolute), `cd folder` (relative), `cd ..` (parent) |
| `ls` | Lists contents of the current directory. | `ls -a` (hidden files), `ls -l` (permissions) |
| `cat` / `less` | Views the contents of a file. | `cat file.txt` |
| `mkdir` | Creates a new directory (folder). | `mkdir new_folder` |
| `touch` | Creates a new empty file. | `touch readme.md` |
| `mv` | Moves or renames a file/directory. | `mv old.txt new.txt` |
| `rm`/`rmdir` | Removes (deletes) a file or directory. | `rm file.txt`, `rm -r folder` (dir), `rm -f` (force) |
| `cp` | Copies a file or directory. | `cp file.txt copy.txt`, `cp -r folder folder2` (dir) |
| `echo` | Prints text to the terminal; can write to files. | `echo "text"`, `echo "text" > file.txt` (overwrite), `>>` (append) |
| `head` / `tail` | Shows the beginning or end of a file. | `head file.txt` |
| `chown` / `chmod` | Changes file ownership / permissions. | `chmod +x script.sh` |
| `man` | Shows the manual/help page for a command. | `man ls` |

## Options and Flags
*Специальные аргументы, меняющие поведение команды.*

| Тип опции | Синтаксис | Пример | Описание |
| :--- | :--- | :--- | :--- |
| **Long form** | `--option` | `ls --version`<br>`ls --help` | Выводит версию или справку по команде. |
| **Short form** | `-o` | `ls -a` | Однобуквенные флаги. Показывает скрытые файлы (начинающиеся с точки). |
| **Chaining** | `-abc` | `ls -ahs` | Позволяет объединять несколько коротких флагов в один. |
| **Short + Value** | `-o value` | `ls -w 50` | Значение передается через **пробел**. |
| **Long + Value** | `--option=value`<br>`--option value` | `ls --width=50`<br>`ls --width 50` | Значение передается через **`=`** или **пробел**. |
| **Optional Value** | `--option=value` | `ls --color=never` | Значение **строго прикрепляется** через `=`. Если написать `ls --color never`, слово `never` будет воспринято как имя файла. |

## Creating project

```bash
cd project_path
```
```bash
mkdir new_directory_name
```
```bash
touch new_file_name
```
```bash
cp <file> <destination>
```
```bash
mv <filename> <new_filename>/<destination>
```
```bash
echo text >> filename
```


## Bash Scripting

[Bash Scripting Review](https://www.freecodecamp.org/learn/relational-databases-v9/review-bash-scripting/review-bash-scripting)

1. First type to the terminal:
    ```bash
    chmod +x file_name.sh
    ```
2. Then bash file script `.sh` first line:
    ```bash
    #!/bin/bash
    ```

    ```bash
    # comment text
    ```

### Basics

| Concept | Rule |
|---|---|
| Shebang | `#!/bin/bash`  first line |
| File extension | `.sh` (convention) |
| Run | `bash f.sh` / `sh f.sh` / `./f.sh` (needs `+x`) |
| Comments | `# ...` to end of line |
| Multi-line comment | `: ' ... '` |
| Sequential | Runs top → bottom |
| Command separator | `;` (`cmd1; cmd2`) |
| Exit script | `exit N` |

---

### Variables

| Rule | Detail |
|---|---|
| Assign | `NAME=value` — **no spaces** around `=` |
| Spaces in value | `NAME="hello world"` (double quotes) |
| Use | `$NAME` or `${NAME}` |
| Scope | Only usable **below** definition |
| Single quotes | Literal, no interpolation: `'$NAME'` |
| Double quotes | Interpolation: `"$NAME"` |
| Export to child | `export NAME=value` |
| Read-only | `readonly NAME` |
| Unset | `unset NAME` |
| Default value | `${VAR:-default}` |
| Assign if empty | `${VAR:=default}` |

---

### User Input & Output

| Command | Purpose |
|---|---|
| `read VAR` | Read one line into `VAR` |
| `read -p "Prompt: " VAR` | Prompt + read |
| `read -a ARR` | Read into array |
| `echo $X` | Print |
| `echo -e "...\n..."` | Enable escapes (`\n`, `\t`) |
| `echo "Line1\nLine2"` | Literal `\n` (no `-e`) |
| `echo ""` | Empty line |
| `printf "%s\n" x` | Formatted output |

---

### Comments & Help

| Command | Purpose |
|---|---|
| `# text` | Single-line comment |
| `: ' ... '` | Multi-line comment / block ignore |
| `help` | List built-ins |
| `help if` | Built-in command info |
| `man ls` | Full manual (`q` to quit) |
| `which python` | Path to executable |
| `type echo` | Built-in / external / keyword / alias |
| `ls --help` | Quick flag summary |

---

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

---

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

> Spaces required inside `[[ ]]` and around operators. Exit status: `0` = true, `1` = false.

---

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

---

### Exit Status & Command Chaining

| Symbol / Var | Meaning |
|---|---|
| `$?` | Last exit status (`0` = ok) |
| `127` | Command not found |
| `1` | General error |
| `cmd1; cmd2` | Run sequentially |
| `cmd1 && cmd2` | `cmd2` if `cmd1` succeeds |
| `cmd1 \|\| cmd2` | `cmd2` if `cmd1` fails |
| `cmd1 & cmd2` | `cmd1` in background |

---

### Subshells & Command Substitution

| Syntax | Meaning |
|---|---|
| `( cmds )` | Subshell — separate env, parent vars unchanged |
| `$( cmd )` | Capture stdout as string |
| `$(( expr ))` | Capture arithmetic result |
| `cmd &` | Background |
| `wait` | Wait for background jobs |

---

### Control Flow — `if / elif / else`

| Syntax | Notes |
|---|---|
| `if [[ cond ]]; then ...; fi` | One-liner form |
| `if ... then ... elif ... else ... fi` | Full chain |
| Mix `[[ ]]` and `(( ))` | Allowed in same chain |
| `case "$x" in pat1) ;; *) ;; esac` | Pattern matching |

---

### Loops

| Loop | Syntax |
|---|---|
| While | `while [[ cond ]]; do ...; done` |
| Until | `until [[ cond ]]; do ...; done` |
| For-in (list) | `for x in a b c; do ...; done` |
| For (C-style) | `for (( i=0; i<n; i++ )); do ...; done` |
| For (range) | `for i in {1..5}; do ...; done` |
| Break / Continue | `break` / `continue` |

---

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

---

### Functions

| Item | Syntax |
|---|---|
| Define | `name() { ... }` |
| Call | `name` / `name arg1 arg2` |
| Args inside | `$1`, `$2`, `$@`, `$#` |
| Return status | `return N` (`0` = ok) |
| Return value | `echo ...` + `$(fn)` (capture) |
| Local var | `local x=1` |

---

### Random Numbers

| Pattern | Meaning |
|---|---|
| `$RANDOM` | 0 – 32767 |
| `$(( RANDOM % N ))` | 0 – N-1 |
| `$(( RANDOM % N + 1 ))` | 1 – N |
| Random array item | `${ARR[$(( RANDOM % ${#ARR[@]} ))]}` |

---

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

---

### File & Command Inspection

| Command | Purpose |
|---|---|
| `touch f.sh` | Create / update timestamp |
| `ls -l` | Detailed listing (permissions) |
| `type cmd` | Built-in / external / keyword / alias |
| `which cmd` | Full path |
| `help` | List built-ins |
| `man cmd` | Manual |
| `cmd --help` | Quick flags |

---

### Script Files & Execution

| Method | Notes |
|---|---|
| `bash f.sh` | Run with bash |
| `sh f.sh` | Run with sh |
| `./f.sh` | Direct execute (needs `+x`) |
| `source f.sh` / `. f.sh` | Run in current shell (vars persist) |

---

### Permissions

| Symbol | Meaning |
|---|---|
| `-rwxr-xr-x` | Type + 3×(`rwx`) |
| `r` / `w` / `x` | Read / write / execute |
| `chmod +x f.sh` | Add execute for all |
| `chmod 755 f.sh` | Owner rwx, others rx |
| `chmod u+x f.sh` | Add execute for owner |

> "Permission denied" on `./f.sh` → file lacks `x` bit.

---

### Script Structure

| Order | Element |
|---|---|
| 1 | Shebang `#!/bin/bash` |
| 2 | Description comments |
| 3 | Variable declarations |
| 4 | Function definitions |
| 5 | Main logic |
| 6 | `exit 0` (optional) |

**Master script pattern** (sequential automation):

```bash
#!/bin/bash
./setup.sh
./processing.sh
./cleanup.sh
```