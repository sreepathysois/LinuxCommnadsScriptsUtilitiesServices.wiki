# Linux Basic Commands 

# 🐧 Basic Linux Commands Cheat Sheet

## 📍 Navigation & Directory Commands

| Command | Example | Explanation |
|--------|---------|-------------|
| `pwd` | `pwd` | Shows the **current working directory** path. |
| `ls` | `ls` | Lists files and directories in the current location. |
| `ls -la` | `ls -la` | Lists **all** files including hidden ones, with detailed info like permissions and size. |
| `mkdir` | `mkdir projects` | Creates a **new directory** named `projects`. |
| `cd` | `cd projects` | Moves into the specified directory. |
| `cd ..` | `cd ..` | Moves **one level up** (to parent directory). |
| `cd ~` | `cd ~` | Takes you to your **home directory**. |
| `cd /` | `cd /` | Takes you to the **root directory**. |

---

## 📁 File & Directory Operations

| Command | Example | Explanation |
|--------|---------|-------------|
| `rm` | `rm file.txt` | Deletes a **file**. |
| `rm -rf` | `rm -rf folder` | Deletes **folder and its contents** recursively, **forcefully**. *Dangerous — no confirmation!* |
| `mv` | `mv old.txt new.txt` | Renames a file. Also used to **move** files. |
| `cp` | `cp file1.txt /tmp/` | Copies a file to another location. |
| `cp -r` | `cp -r folder /backup/` | Copies a **directory** recursively. |

---

## 🔐 Ownership & Permission Commands

| Command | Example | Explanation |
|--------|---------|-------------|
| `chown` | `chown user:group file.txt` | Changes **ownership** of file or directory. |
| `chmod` | `chmod 755 script.sh` | Changes permissions of a file or directory. `755` = owner full access, others read/execute. |

### Permission Basics

| Symbol | Meaning |
|-------|---------|
| `r` | read |
| `w` | write |
| `x` | execute |
| `u` | user/owner |
| `g` | group |
| `o` | others |
| `a` | all |

Example:
chmod u+x script.sh


Adds execute permission for the owner.

---

## 📄 Viewing & Editing Files

| Command | Example | Explanation |
|--------|---------|-------------|
| `cat` | `cat file.txt` | Displays the contents of `file.txt` on the terminal. |
| `gedit filename` | `gedit notes.txt` | Opens **GUI text editor** (for desktop Linux). |
| `vi filename` | `vi notes.txt` | Opens file in **vi editor**. Press `i` to insert text, `:wq` to save & exit. |
| `nano filename` | `nano notes.txt` | Opens file in **nano editor** (easy CLI editor). |

---

## 🛠️ Extra Useful Commands

| Command | Example | Explanation |
|--------|---------|-------------|
| `touch` | `touch index.html` | Creates an **empty file**. |
| `clear` | `clear` | Clears the terminal screen. |
| `history` | `history` | Shows the list of previously used commands. |
| `whoami` | `whoami` | Prints the current logged-in username. |

---
