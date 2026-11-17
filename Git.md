[Collection of .gitignore templates](https://github.com/github/gitignore)

Create a new repository on the command line
```bash
echo "# project-name" >> README.md
git init
git add README.md
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/krisstianeF/project-name.git
git push -u origin main
```

Push an existing repository from the command line
```bash
git remote add origin https://github.com/krisstianeF/project-name.git
git branch -M main
git push -u origin main
```


## Git Commands

`git <command>`

| Command | Usage | Description |
|---|---|---|
| `clone` | `git clone <url>` | clone a repository |
| `init` | `git init` | Create a new Git repository in the current directory |
| `add` | `git add .`<br>`git add <file_name>` | Stage all changes / a specific file |
| `commit` | `git commit -m "short message goes here"` | Save staged changes with a message |
| `push` | `git push -u origin main` | Upload commits to remote; `-u` sets upstream |

| Command | Usage | Description |
|---|---|---|
| `status` | `git status` | show the current state of your working directory |
| `log` |  | list all prior commits with helpful information |
| `config` | `git config --global user.name "<name>"` | set configuration variables that are responsible for how Git operates on your machine |
| `pull` | `git pull` | Fetch + merge remote changes into current branch |
| `remote` | `git remote -v`<br>`git remote add origin <url>` | List remotes / add a remote named `origin` |
| `branch` | `git branch`(to see branches) <br>`git branch <branch_name>` | List branches / create a new branch |
| `checkout` | `git checkout <branch_name>` | Switch to a branch (older command; also restores files) |
| `switch` | `git switch <branch_name>` | Switch to a branch (newer, safer for branches only) |

| Command | Usage | Description |
|---|---|---|
| `fetch` | `git fetch`<br>`git fetch origin` | Download remote changes without merging them into the current branch |
| `merge` | `git merge <branch_name>` | Join another branch's history into the current branch |
| `reset` | `git reset --soft HEAD~1`<br>`git reset --mixed HEAD~1`<br>`git reset --hard HEAD~1` | Move HEAD / undo commits:<br>`--soft` — keep changes staged<br>`--mixed` — keep changes unstaged (default)<br>`--hard` — discard all changes |
| `rebase` |  | ebase in Git is a way to move or combine a sequence of commits from one branch onto another |

> `checkout` = switch branches and restore files;  
> `switch` = branches only.  
> `git switch -c <branch_name>` creates + switches in one step.


## Git Flags

`git <command> <flag>`

| Command | Flag | Meaning |
|---|---|---|
| `git` | `--version` | Show Git version |
| `git config` | `--list` | List all settings |
|  | `--list --show-origin` | List settings with source file |
|  | `--global` | Apply to current user only |
|  | `user.name "<name>"` | Set commit author name |
|  | `user.email <email>` | Set commit author email |
|  | `core.editor <editor>` |  |
| `git commit` | `-m "msg"` | Inline commit message |
| `git branch` | `-M <name>` | Force rename branch |
| `git push` | `-u origin <branch>` | Set upstream on push |
| `git switch` | `-b <name>` | Create + switch to new branch |
| `git commit` | `-c <commit>` | Reuse a previous commit's message (opens editor) |


## Generating SSH and GPG Keys

To generate a GPG key, you'll need to run:
```bash
gpg --full-generate-key
```

For an SSH key, you'll run:
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```
*`ed25519` is a modern public-key signature algorithm.*

## CI/CD

`CI` Continuous Integration  
`CD` Continuous Delivery or Continuous Deployment 

Together, these processes allow you to automatically deploy changes to your application after ensuring those changes are functional.