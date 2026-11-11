Bash stands for Bourne Again SHell, and is arguably the most common shell you will encounter in Unix-like environments. As such, it can be very beneficial to understand how to navigate this shell and use the common commands.

[review](https://www.freecodecamp.org/learn/relational-databases-v9/review-bash-commands/review-bash-commands)

[Bash Scripting Review](https://www.freecodecamp.org/learn/relational-databases-v9/review-bash-scripting/review-bash-scripting)

### CLI Shortcuts Reference

| Action | Input | Availability or context |
| :--- | :--- | :--- |
| Move backward | `Up Arrow` | Linux, macOS, and PowerShell |
| Move forward | `Down Arrow` | Linux, macOS, and PowerShell |
| Complete a suggestion | `Tab` | Linux, macOS, and PowerShell (suggestions depend on the shell, the command you are typing, and your configuration) |
| Clear the terminal | `Control` + `L` | Linux, macOS, and PowerShell (PowerShell's `cls` command clears the screen the same way) |
| Stop a running process | `Control` + `C` | Linux, macOS, and PowerShell (in PowerShell this also copies text, and only interrupts a command when nothing is selected to copy) |
| Suspend the foreground process | `Control` + `Z` | Linux and macOS only, no PowerShell alternative (use `bg` to resume it in the background or `fg` to resume it in the foreground) |
| Rerun the previous command | `!!` | Linux and macOS only, no PowerShell alternative |

### Bash commands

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

### Options and Flags
*Специальные аргументы, меняющие поведение команды.*

| Тип опции | Синтаксис | Пример | Описание |
| :--- | :--- | :--- | :--- |
| **Long form** | `--option` | `ls --version`<br>`ls --help` | Выводит версию или справку по команде. |
| **Short form** | `-o` | `ls -a` | Однобуквенные флаги. Показывает скрытые файлы (начинающиеся с точки). |
| **Chaining** | `-abc` | `ls -ahs` | Позволяет объединять несколько коротких флагов в один. |
| **Short + Value** | `-o value` | `ls -w 50` | Значение передается через **пробел**. |
| **Long + Value** | `--option=value`<br>`--option value` | `ls --width=50`<br>`ls --width 50` | Значение передается через **`=`** или **пробел**. |
| **Optional Value** | `--option=value` | `ls --color=never` | Значение **строго прикрепляется** через `=`. Если написать `ls --color never`, слово `never` будет воспринято как имя файла. |

### Creating project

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