## Bash commands

| Command | Meaning |
| :--- | :--- |
| `pwd` | Print working directory (current path) |
| `cd` | Change directory |
| `ls` | List directory contents |
| `cat` | Print file contents to stdout |
| `less` | View file page-by-page (scroll, search) |
| `more` | View file page-by-page (simpler than `less`) |
| `head` | Show first lines of a file (default 10) |
| `tail` | Show last lines of a file (default 10) |
| `mkdir` | Create a directory |
| `rmdir` | Remove an empty directory |
| `touch` | Create an empty file / update timestamp |
| `cp` | Copy files or directories |
| `mv` | Move or rename files / directories |
| `rm` | Remove files or directories |
| `ln` | Create hard / symbolic links |
| `echo` | Print text or variable values |
| `printf` | Formatted output |
| `read` | Read a line of input into a variable |
| `find` | Search for files by name, type, size, time |
| `locate` | Find files by name using a prebuilt index |
| `which` | Show full path of an executable |
| `whereis` | Locate binary, source, and man page |
| `type` | Show how a name is interpreted (built-in / external / alias / keyword) |
| `file` | Identify a file's type |
| `stat` | Show detailed file metadata |
| `du` | Show disk usage of files / directories |
| `df` | Show free disk space on filesystems |
| `wc` | Count lines, words, characters |
| `sort` | Sort lines of text |
| `uniq` | Filter / count adjacent duplicate lines |
| `cut` | Extract columns / characters from each line |
| `paste` | Merge lines of files side by side |
| `tr` | Translate or delete characters |
| `sed` | Stream editor — find & replace, transform text |
| `awk` | Pattern-based text processing, field extraction |
| `grep` | Search text using patterns (regex) |
| `diff` | Compare two files line by line |
| `comm` | Compare two sorted files (common / unique lines) |
| `tee` | Split output — write to stdout and files |
| `xargs` | Build command lines from stdin |
| `basename` | Strip directory from a path |
| `dirname` | Strip filename from a path |
| `realpath` | Resolve a path to its absolute canonical form |
| `chmod` | Change file permissions |
| `chown` | Change file owner / group |
| `chgrp` | Change file group |
| `umask` | Set default permissions for new files |
| `tar` | Create / extract / list archive files |
| `gzip` / `gunzip` | Compress / decompress files (`.gz`) |
| `bzip2` / `bunzip2` | Compress / decompress files (`.bz2`) |
| `xz` / `unxz` | Compress / decompress files (`.xz`) |
| `zip` / `unzip` | Create / extract `.zip` archives |
| `ps` | List running processes |
| `top` / `htop` | Live process / resource monitor |
| `kill` | Send a signal to a process (default: TERM) |
| `killall` | Send a signal to all processes by name |
| `pkill` | Send a signal to processes by pattern |
| `pgrep` | Find process IDs by name / pattern |
| `jobs` | List background jobs of the current shell |
| `bg` | Resume a suspended job in the background |
| `fg` | Resume a suspended job in the foreground |
| `nohup` | Run a command immune to hangups |
| `wait` | Wait for background jobs to finish |
| `sleep` | Pause for a given number of seconds |
| `time` | Measure execution time of a command |
| `date` | Print / set date and time |
| `cal` | Print a calendar |
| `uptime` | Show how long the system has been running |
| `whoami` | Print current username |
| `id` | Show user / group IDs |
| `who` / `w` | Show logged-in users |
| `hostname` | Print or set the hostname |
| `uname` | Print system information (kernel, arch) |
| `env` | Print environment variables |
| `printenv` | Print environment variables |
| `export` | Mark a variable for child processes |
| `set` / `unset` | Set / unset shell variables and options |
| `alias` / `unalias` | Define / remove a command alias |
| `history` | Show command history |
| `source` / `.` | Run a script in the current shell |
| `eval` | Evaluate a string as shell code |
| `exec` | Replace the shell with a command |
| `exit` | Exit the shell / script with a status |
| `clear` | Clear the terminal screen |
| `reset` | Reset the terminal |
| `man` | Show a command's manual page |
| `help` | Show help for shell built-ins |
| `info` | Browse GNU documentation |
| `apropos` | Search man page descriptions |
| `ssh` | Connect to a remote host over SSH |
| `scp` | Copy files over SSH |
| `sftp` | Interactive file transfer over SSH |
| `rsync` | Sync files locally or over SSH |
| `curl` | Transfer data with URLs (HTTP, FTP, …) |
| `wget` | Download files from the web |
| `ping` | Test reachability of a host |
| `traceroute` | Trace the route packets take to a host |
| `netstat` / `ss` | Show network connections and sockets |
| `ip` | Show / configure network interfaces and routes |
| `ifconfig` | Show / configure network interfaces (legacy) |
| `nslookup` / `dig` | Query DNS records |
| `nc` | Netcat — TCP/UDP connections, port checks |
| `cron` / `crontab` | Schedule recurring jobs |
| `at` | Schedule a one-time job |
| `systemctl` | Manage systemd services and units |
| `service` | Manage SysV services |
| `journalctl` | Read systemd journal logs |
| `dmesg` | Print kernel ring buffer messages |
| `mount` / `umount` | Mount / unmount filesystems |
| `lsblk` | List block devices |
| `fdisk` | Partition a disk |
| `mkfs` | Create a filesystem on a device |
| `useradd` / `userdel` | Add / remove a user |
| `passwd` | Change a user's password |
| `groupadd` / `groupdel` | Add / remove a group |
| `sudo` | Run a command as another user (default: root) |
| `su` | Switch user |
| `apt` / `apt-get` | Debian/Ubuntu package manager |
| `dnf` / `yum` | Fedora/RHEL package manager |
| `pacman` | Arch Linux package manager |
| `brew` | macOS package manager |
| `make` | Build projects from a Makefile |
| `gcc` / `clang` | C / C++ compiler |
| `python` / `python3` | Python interpreter |
| `node` / `npm` | Node.js runtime / package manager |
| `git` | Version control |
| `docker` | Manage containers |
| `vim` / `nano` / `emacs` | Terminal text editors |
| `less` | Page through output / files |


## Bash Flags

| Command | Short | Long | Meaning |
| :--- | :--- | :--- | :--- |
| **`ls`** | `-a` | `--all` | show hidden files (`.` prefix) |
| | `-l` | — | long format (permissions, owner, size, date) |
| | `-h` | `--human-readable` | human-readable sizes (`1K`, `2M`) |
| | `-t` | — | sort by modification time (newest first) |
| | `-r` | `--reverse` | reverse order |
| | `-R` | `--recursive` | recursive (include subdirs) |
| | `-S` | — | sort by size |
| | `-1` | — | one entry per line |
| | `-d` | `--directory` | list directory itself, not contents |
| | `-A` | `--almost-all` | like `-a`, but skip `.` and `..` |
| **`cd`** | `..` | — | parent directory |
| | `~` | — | home directory |
| | `-` | — | previous directory (`$OLDPWD`) |
| **`cp`** | `-r` | `--recursive` | recursive (copy directories) |
| | `-i` | `--interactive` | prompt before overwrite |
| | `-f` | `--force` | force (no prompt) |
| | `-v` | `--verbose` | verbose (show what's copied) |
| | `-p` | `--preserve` | preserve mode / ownership / timestamps |
| | `-u` | `--update` | copy only if source is newer |
| | `-a` | `--archive` | `-dR --preserve=all` (archive copy) |
| **`mv`** | `-i` | `--interactive` | prompt before overwrite |
| | `-f` | `--force` | force |
| | `-v` | `--verbose` | verbose |
| | `-n` | `--no-clobber` | never overwrite |
| | `-u` | `--update` | move only if source is newer |
| **`rm`** | `-r` | `--recursive` | recursive (directories) |
| | `-f` | `--force` | force (no errors, no prompt) |
| | `-i` | `--interactive` | prompt before each removal |
| | `-v` | `--verbose` | verbose |
| | `-d` | `--dir` | remove empty directories |
| | `-I` | `--interactive=once` | prompt once before removing >3 files |
| **`mkdir`** | `-p` | `--parents` | create parents as needed (no error if exists) |
| | `-v` | `--verbose` | verbose |
| | `-m` | `--mode` | set permissions (`-m 755`) |
| **`touch`** | `-a` | — | change access time only |
| | `-m` | — | change modification time only |
| | `-c` | `--no-create` | don't create if missing |
| | `-t` | — | use specific timestamp `[[CC]YY]MMDDhhmm[.ss]` |
| **`head`** | `-n N` | `--lines=N` | first `N` lines (default `10`) |
| | `-c N` | `--bytes=N` | first `N` bytes |
| | `-q` | `--quiet` | never print headers |
| **`tail`** | `-n N` | `--lines=N` | last `N` lines (default `10`) |
| | `-f` | `--follow` | follow file (live updates) |
| | `-F` | `--follow=name --retry` | follow even through rotation |
| | `-c N` | `--bytes=N` | last `N` bytes |
| **`cat`** | `-n` | `--number` | number all lines |
| | `-b` | `--number-nonblank` | number non-blank lines |
| | `-A` | `--show-all` | show invisible chars (`$`, `^I`) |
| | `-s` | `--squeeze-blank` | squeeze multiple blank lines |
| | `-E` | `--show-ends` | show `$` at end of each line |
| | `-T` | `--show-tabs` | show tabs as `^I` |
| **`grep`** | `-i` | `--ignore-case` | case-insensitive |
| | `-r` | `--recursive` | recursive |
| | `-n` | `--line-number` | show line numbers |
| | `-v` | `--invert-match` | invert match (exclude) |
| | `-l` | `--files-with-matches` | filenames only |
| | `-c` | `--count` | count matches |
| | `-w` | `--word-regexp` | whole-word match |
| | `-E` | `--extended-regexp` | extended regex (ERE) |
| | `-F` | `--fixed-strings` | literal string (no regex) |
| | `-o` | `--only-matching` | print only matched part |
| **`find`** | `-name PAT` | — | match name (glob) |
| | `-iname PAT` | — | case-insensitive name match |
| | `-type f\|d\|l` | — | file / directory / symlink |
| | `-size +1M` | — | size filter |
| | `-mtime -7` | — | modified within 7 days |
| | `-exec CMD {} \;` | — | run command per result |
| | `-delete` | — | delete matches |
| | `-maxdepth N` | — | limit recursion depth |
| **`chmod`** | `+x` / `-x` | — | add / remove execute |
| | `+r` / `-r` | — | read |
| | `+w` / `-w` | — | write |
| | `u` / `g` / `o` / `a` | — | user / group / other / all |
| | `755` / `644` | — | octal modes |
| | `-R` | `--recursive` | recursive |
| | `-v` | `--verbose` | verbose |
| **`chown`** | `user` | — | change owner |
| | `user:group` | — | change owner + group |
| | `-R` | `--recursive` | recursive |
| | `-v` | `--verbose` | verbose |
| **`tar`** | `-c` | `--create` | create archive |
| | `-x` | `--extract` | extract |
| | `-t` | `--list` | list contents |
| | `-f FILE` | `--file=FILE` | archive filename |
| | `-v` | `--verbose` | verbose |
| | `-z` | `--gzip` | gzip (`.tar.gz`) |
| | `-j` | `--bzip2` | bzip2 (`.tar.bz2`) |
| | `-J` | `--xz` | xz (`.tar.xz`) |
| | `-C DIR` | `--directory=DIR` | change to `DIR` first |
| | `-p` | `--preserve-permissions` | keep permissions |
| **`ps`** | `-e` / `-A` | `--everyone` | all processes |
| | `-f` | `--full` | full format |
| | `-u USER` | `--user=USER` | by user |
| | `aux` | — | BSD style: all + details |
| | `-o FMT` | `--format=FMT` | custom columns |
| **`kill`** | `-9` | `--signal=KILL` | SIGKILL (force) |
| | `-15` | `--signal=TERM` | SIGTERM (default, graceful) |
| | `-l` | `--list` | list signals |
| | `-s SIG` | `--signal=SIG` | send named signal |
| **`du`** | `-h` | `--human-readable` | human-readable |
| | `-s` | `--summarize` | summary only |
| | `-a` | `--all` | all files |
| | `-c` | `--total` | grand total |
| | `--max-depth=N` | — | limit depth |
| **`df`** | `-h` | `--human-readable` | human-readable |
| | `-T` | `--print-type` | show filesystem type |
| | `-i` | `--inodes` | inode usage |
| | `-a` | `--all` | include pseudo FS |
| **`wc`** | `-l` | `--lines` | count lines |
| | `-w` | `--words` | count words |
| | `-c` | `--bytes` | count bytes |
| | `-m` | `--chars` | count characters |
| **`sort`** | `-n` | `--numeric-sort` | numeric sort |
| | `-r` | `--reverse` | reverse |
| | `-u` | `--unique` | unique |
| | `-k N` | `--key=N` | sort by column `N` |
| | `-t C` | `--field-separator=C` | field separator char |
| | `-h` | `--human-numeric-sort` | human sizes (`1K`, `2M`) |
| | `-f` | `--ignore-case` | case-insensitive |
| **`uniq`** | `-c` | `--count` | count occurrences |
| | `-d` | `--repeated` | duplicates only |
| | `-u` | `--unique` | unique only |
| | `-i` | `--ignore-case` | case-insensitive |
| **`cut`** | `-d C` | `--delimiter=C` | delimiter |
| | `-f N` | `--fields=N` | field `N` (with `-d`) |
| | `-c N` | `--characters=N` | character position |
| | `--complement` | — | invert selection |
| **`sed`** | `-i` | `--in-place` | edit in place |
| | `-n` | `--quiet` / `--silent` | suppress default output |
| | `-E` | `--regexp-extended` | extended regex |
| | `-e 'expr'` | `--expression='expr'` | add expression |
| | `-r` | `--regexp-extended` | (alias of `-E`) |
| **`awk`** | `-F C` | `--field-separator=C` | field separator |
| | `-v k=v` | `--assign=k=v` | set variable |
| | `'{print $1}'` | — | print first column |
| **`curl`** | `-o FILE` | `--output=FILE` | save to file |
| | `-O` | `--remote-name` | save as remote name |
| | `-L` | `--location` | follow redirects |
| | `-s` | `--silent` | silent |
| | `-S` | `--show-error` | show errors even with `-s` |
| | `-I` | `--head` | HEAD request (headers only) |
| | `-X M` | `--request=M` | HTTP method |
| | `-d D` | `--data=D` | POST body |
| | `-H "H: v"` | `--header="H: v"` | custom header |
| | `-k` | `--insecure` | skip TLS verification |
| | `-u u:p` | `--user=u:p` | basic auth |
| **`wget`** | `-O FILE` | `--output-document=FILE` | save as `FILE` |
| | `-q` | `--quiet` | quiet |
| | `-c` | `--continue` | continue partial download |
| | `-r` | `--recursive` | recursive |
| | `-np` | `--no-parent` | stay within tree |
| **`ssh`** | `-p PORT` | — | port |
| | `-i KEY` | `--identity=KEY` | identity file |
| | `-L` | — | local port forward |
| | `-R` | — | remote port forward |
| | `-N` | — | no remote command |
| | `-v` | — | verbose |
| **`scp`** | `-r` | `--recursive` | recursive |
| | `-P PORT` | — | port (capital `P`!) |
| | `-i KEY` | `--identity=KEY` | identity file |
| | `-q` | `--quiet` | quiet |
| **`rsync`** | `-a` | `--archive` | archive (recursive + preserve) |
| | `-v` | `--verbose` | verbose |
| | `-z` | `--compress` | compress in transit |
| | `-h` | `--human-readable` | human-readable |
| | `--delete` | — | delete extra files on receiver |
| | `-n` | `--dry-run` | dry run |
| | `-e ssh` | `--rsh=ssh` | use SSH |
| | `-P` | `--partial --progress` | progress + resume |
| | `-u` | `--update` | skip newer files |
| **`echo`** | `-e` | — | enable escapes (`\n`, `\t`) |
| | `-n` | — | no trailing newline |
| | `-E` | — | disable escapes (default) |
| **`printf`** | `%s` / `%d` / `%f` | — | string / int / float |
| | `\n` / `\t` | — | newline / tab |
| **`date`** | `+FMT` | — | format output (`+%Y-%m-%d`) |
| | `-u` | `--utc` | UTC |
| | `-d "STR"` | `--date="STR"` | parse a date string |
| | `-r FILE` | `--reference=FILE` | use file's mtime |
| **`sleep`** | `N` / `N.N` | — | seconds (decimal allowed) |
| | `m` / `h` / `d` | — | suffix: minutes / hours / days |