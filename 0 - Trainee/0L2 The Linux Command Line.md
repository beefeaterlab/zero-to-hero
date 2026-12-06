# 0L2 · The Linux Command Line: Files, Pipes, Processes

| | |
|---|---|
| **Level** | 0 · Trainee |
| **Tracks** | Linux (main) · Monitoring & Backup |
| **Target audience** | Beginners who have finished 0L1 and can SSH to their Ubuntu server |
| **Prerequisites** | [0L1 · Linux Basics](0L1%20Linux%20Basics.md): `lab-ubu-01` with a static IP `192.168.56.10` and key-only SSH |
| **Time** | 7–9 hours (theory 2–3 h, practice 5–6 h) |
| **You will need** | Nothing new: the VMs from 0C1 and 0L1. You'll work on `lab-ubu-01` over SSH |

## Lesson objective

Become comfortable and fast in the Linux terminal: find your way around the filesystem, work with files, search through text and logs, combine commands, and see what the system is doing.

By the end of this lesson you can:

- explain what lives where in the Linux filesystem, and move around it with absolute and relative paths;
- create, copy, move, rename and delete files and folders safely, with wildcards;
- read any file, follow a log live, and find files by name, size or age;
- search text with `grep` and build pipelines that answer real questions;
- use `sudo` correctly, and explain what `root` is;
- find and stop a process that's eating the CPU, and check memory and disk space;
- find help for any command without a search engine.

### What you will have at the end

| Result | Used in |
|---|---|
| A `~/lab` folder structure on `lab-ubu-01`, built entirely from the command line | 0A1 (backup script), the Level 0 capstone |
| **Your own cheat sheet** `~/lab/docs/cheatsheet.md`, with the commands you actually used, copied to your host | Every Linux lesson, and job interviews |
| Your own **aliases** in `~/.bashrc` | Saves typing for the rest of the course |
| One-line commands that answer "how many failed SSH logins?", "what fills the disk?" and "what's eating the CPU?" | Monitoring lessons, 1L2 |
| A `0L2-done` snapshot | A safe point to return to |

## Before you start

### You should already be able to

- Everything from [0L1](0L1%20Linux%20Basics.md): connect to `lab-ubu-01` with an SSH key, use `sudo`, install packages with `apt`, edit a file in `nano`.
- The [shell survival kit](0L1%20Linux%20Basics.md#shell-survival-kit) from 0L1: the prompt, `~`, Tab, `Ctrl+C`, copy and paste in the terminal.

### Quick self-check

- [ ] `ssh lab-ubu-01` (or `ssh youruser@192.168.56.10`) logs me in with my key, without a password.
- [ ] `lab-ubu-01` has a `0L1-done` snapshot.
- [ ] I know how to leave `nano` (`Ctrl+X`) and `vim` (`Esc`, then `:q!`).

## Your lab for this lesson

```
              Host-only network 192.168.56.0/24
   ┌──────────────────┬─────────────────────┐
   │                  │                     │
 Host            lab-ubu-01            lab-ubd-01
 192.168.56.1    Ubuntu Server         Ubuntu Desktop
 SSH client      192.168.56.10         (optional: a second SSH client,
                 where you work        to watch logs in two windows)
```

Open **two** SSH sessions to `lab-ubu-01` for this lesson. Some tasks watch in one window what you do in the other.

---

## Theory

Everything you need for this lesson is in this file. **Theory** explains how the filesystem, the shell, users and processes work. The **[Step-by-step guide](#step-by-step-guide)** after it is your reference for each group of commands, and the **Practice** tasks refer to it. Official documentation is linked in every section for when you want more detail.

### How a command is built

```
ls  -l  -a  /etc
│   └──┬──┘  └─ argument: what to work on
│      └─ options (flags): how to do it
└─ command: what to do
```

- **Options** usually start with `-` (short: `-l`) or `--` (long: `--all`). Short options can be combined: `ls -l -a` is the same as `ls -la`.
- **Arguments** are usually files or folders. Without one, most commands work on the current folder.
- **Linux is case-sensitive.** `Notes.txt`, `notes.txt` and `NOTES.TXT` are three different files. `LS` is not a command.
- **Spaces separate arguments.** A file called `my notes.txt` is two arguments for the shell, unless you write `"my notes.txt"` or `my\ notes.txt`. That's why admins avoid spaces in file names.
- **No news is good news.** Most commands print nothing when they succeed. Silence after `cp` or `mkdir` means it worked.

### The Linux filesystem

**Official documentation:** [Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html) · [`man hier`](https://manpages.ubuntu.com/manpages/noble/en/man7/hier.7.html)

Windows has drive letters: `C:\`, `D:\`. Linux has **one tree** that starts at `/`, called **root**. Other disks, USB sticks and network shares are attached somewhere inside that tree (*mounted*), for example at `/mnt/backup`.

| Folder | What's inside | Windows equivalent |
|---|---|---|
| `/` | The top of the tree. Everything is under it | `C:\` |
| `/etc` | **System configuration**: plain text files. `/etc/ssh/sshd_config`, `/etc/netplan/`, `/etc/hostname` | The registry, `ProgramData` |
| `/home` | Users' home folders: `/home/youruser`, shortened to `~` | `C:\Users` |
| `/root` | The home folder of the `root` user (not the same as `/`!) | The built-in Administrator's profile |
| `/var` | Data that changes: **`/var/log`** (logs), `/var/lib` (databases, package lists), `/var/cache`, `/var/www` (websites) | Event logs, `ProgramData` |
| `/tmp` | Temporary files, emptied at reboot | `%TEMP%` |
| `/usr` | Installed programs and their files. `/usr/bin` holds most commands | `Program Files`, `System32` |
| `/bin`, `/sbin`, `/lib` | On Ubuntu, links to `/usr/bin`, `/usr/sbin`, `/usr/lib` | `System32` |
| `/opt` | Large third-party software installed as one folder | `Program Files` |
| `/boot` | The Linux kernel and the boot loader files | The boot partition |
| `/dev` | **Devices** as files: disks (`/dev/sda`), terminals, `/dev/null` | Device Manager |
| `/proc`, `/sys` | **Not real files**: a live view of the kernel, processes and hardware. `/proc/cpuinfo`, `/proc/meminfo` | Task Manager, `msinfo32` |
| `/mnt`, `/media` | Where other disks are mounted, by hand (`/mnt`) or automatically (`/media`) | `D:\`, `E:\` |
| `/srv` | Data served by this machine: file shares, FTP | Shared folders |
| `/run` | Runtime data, recreated at every boot | — |

> **Everything is a file.** Disks, terminals, even the kernel's settings appear as files. `cat /proc/uptime` reads a number straight from the kernel. This idea is why the same few commands (`cat`, `grep`, `less`) work on almost everything in Linux.

### Paths: absolute and relative

**Absolute** paths start at `/` and work from anywhere: `/var/log/syslog`.
**Relative** paths start from where you are now (`pwd` shows it): `log/syslog` works only if you are in `/var`.

| Shortcut | Means |
|---|---|
| `~` | Your home folder (`/home/youruser`) |
| `.` | The current folder |
| `..` | The folder one level up |
| `-` | With `cd`: the previous folder you were in |
| `/` at the start | The root of the tree |

Example: you're in `/home/youruser/lab/docs`. Then `..` is `/home/youruser/lab`, `../scripts` is `/home/youruser/lab/scripts`, and `~/lab/scripts` is the same folder from anywhere.

### Wildcards and brace expansion

The **shell**, not the command, turns patterns into a list of file names before the command runs:

| Pattern | Matches | Example |
|---|---|---|
| `*` | Anything, including nothing | `*.log` → every file ending in `.log` |
| `?` | Exactly one character | `file?.txt` → `file1.txt`, `fileA.txt` |
| `[abc]`, `[0-9]` | One character from the set | `report[0-9].txt` |
| `{a,b,c}` | **Brace expansion**: makes a list, files don't have to exist | `mkdir {docs,scripts,logs}` → three folders |
| `{1..5}` | A sequence | `touch day{1..5}.txt` → five files |

`*` doesn't match hidden files (names starting with `.`). Test any pattern safely with `echo` first: `echo *.log` shows what the command would get.

### Users, root and sudo

**Official documentation:** [`sudo` manual](https://manpages.ubuntu.com/manpages/noble/en/man8/sudo.8.html) · [Ubuntu Server: user management](https://documentation.ubuntu.com/server/how-to/security/user-management/)

Every file and every process belongs to a **user**. Normal users can change their own files and nothing that belongs to the system.

**`root`** is the superuser, user number 0. It can do anything: read every file, kill every process, delete the whole system. On Ubuntu you can't log in as `root` directly. Instead, trusted users use **`sudo`** to run single commands as root:

| Command | What it does | When to use it |
|---|---|---|
| `sudo command` | Runs **one** command as root, after asking for **your** password | Almost always |
| `sudo -i` | Opens a **root shell** (prompt ends with `#`) until you type `exit` | Several admin commands in a row. Leave it as soon as you're done |
| `sudo -u otheruser command` | Runs a command as another user | Testing what another user can do |
| `sudo -l` | Lists what you're allowed to do with `sudo` | Checking your rights |

Who may use `sudo`? On Ubuntu, members of the **`sudo` group** (`id` or `groups` shows yours). Every `sudo` use is **logged** to `/var/log/auth.log`, with who ran what. When a user without rights tries, the log records that too.

> **Why not stay root all the time?** Because there's no undo. `rm -rf` in the wrong folder as root deletes the system; as a normal user, it deletes only your own files and fails on the rest. `sudo` also makes you stop for a second and think, and it leaves a record. File permissions in detail are the topic of lesson 1L1.

### Standard streams, redirection and pipes

**Official documentation:** [`man bash`](https://manpages.ubuntu.com/manpages/noble/en/man1/bash.1.html) (sections *REDIRECTION* and *Pipelines*)

Every command has three standard streams:

```
            ┌───────────┐ ── stdout (1): normal output ──▶ screen
 stdin (0) ▶│  command  │
            └───────────┘ ── stderr (2): error messages ──▶ screen
```

You can send them somewhere else:

| Syntax | What it does |
|---|---|
| `command > file` | Output to a file. **Overwrites** the file without asking |
| `command >> file` | Output **appended** to the end of the file |
| `command 2> file` | Errors to a file |
| `command > file 2>&1` | Output **and** errors to the same file |
| `command 2>/dev/null` | Throw errors away. `/dev/null` is a black hole |
| `command < file` | Read input from a file |
| `command1 \| command2` | A **pipe**: the output of the first becomes the input of the second |
| `command \| tee file` | Show the output **and** save it to a file |

**Pipes are the Unix superpower.** Each tool does one small job well, and you chain them together:

```bash
grep "Failed password" /var/log/auth.log | wc -l
#   └─ find lines with failed SSH logins ─┘  └─ count them
```

Small tools you'll pipe into all the time:

| Tool | Does | Example |
|---|---|---|
| `grep` | Keeps lines that match | `\| grep -i error` |
| `wc -l` | Counts lines | `\| wc -l` |
| `sort` | Sorts lines (`-n` numbers, `-h` sizes like 4K/2G, `-r` reverse) | `\| sort -h` |
| `uniq -c` | Counts repeated **neighbouring** lines, so `sort` first | `\| sort \| uniq -c` |
| `head`, `tail` | First or last lines | `\| head -5` |
| `cut`, `awk` | Picks columns | `\| awk '{print $1}'` |
| `less` | Lets you scroll through long output | `\| less` |

### Processes

**Official documentation:** [`man ps`](https://manpages.ubuntu.com/manpages/noble/en/man1/ps.1.html) · [`man kill`](https://manpages.ubuntu.com/manpages/noble/en/man1/kill.1.html) · [htop](https://htop.dev/)

A **process** is a running program. Each has a **PID** (process ID), an **owner** (user), and a **parent** that started it. PID 1 is `systemd`, the first process, which starts everything else.

| Tool | Shows |
|---|---|
| `top` | Live list, sorted by CPU. Built in everywhere |
| `htop` | The same, friendlier: colours, mouse, tree view, easy kill. Installed in 0L1 |
| `ps aux` | A snapshot of all processes, for piping into `grep` |
| `pgrep name` | Just the PIDs of processes with that name |
| `uptime` | How long the system has been up, and the **load average** |
| `free -h` | Memory and swap |
| `df -h` | Free space on each filesystem |
| `du -sh folder` | How much space a folder uses |

**Load average** (three numbers in `uptime`, `top` and `htop`): the average number of processes running or waiting, over the last 1, 5 and 15 minutes. Compare it with the number of CPUs (`nproc`): load **2.0 on 2 CPUs** means fully busy; **6.0 on 2 CPUs** means things are waiting.

**Memory:** Linux uses free memory as a disk cache, so `free` often shows little *free*. Look at **available**: that's what programs can still get.

**Stopping a process** sends it a **signal**:

| Command | Signal | Effect |
|---|---|---|
| `Ctrl+C` in its terminal | SIGINT (2) | "Please stop": most programs exit cleanly |
| `kill PID` | SIGTERM (15) | "Please finish and exit": the polite default |
| `kill -9 PID` | SIGKILL (9) | Killed instantly by the kernel, no cleanup. **Last resort** |
| `pkill name` | SIGTERM | By name instead of PID. Check with `pgrep name` first |

**Foreground and background.** A command ending in `&` runs in the background and gives you the prompt back. `jobs` lists them, `fg` brings one back, `Ctrl+Z` pauses the current one, `bg` continues it in the background.

### Getting help without a search engine

| Command | Gives you |
|---|---|
| `command --help` | A short summary of options. Pipe long ones into `less` |
| `man command` | The full manual. `/word` searches, `n` next match, `q` quits |
| `man -k keyword` | Searches all manual page titles: `man -k password` |
| `man 5 passwd` | Section 5 (file formats) instead of section 1 (the `passwd` command) |
| `type command` | Is it a program, an alias or a shell built-in? |
| `which command` | Where the program file is |
| `help cd` | Help for shell built-ins like `cd`, which have no `man` page of their own |

Ubuntu's manual pages are also online: [manpages.ubuntu.com](https://manpages.ubuntu.com/).

Manual sections you'll meet: **1** user commands, **5** file formats (`man 5 sshd_config`), **7** overviews (`man 7 hier`), **8** admin commands (`man 8 sudo`).

---

## Step-by-step guide

Use this guide during the practice and as a reference later. All commands work on Ubuntu Server and Ubuntu Desktop.

### Moving around

```bash
pwd                  # where am I?
cd /etc              # absolute path
cd ssh               # relative: now in /etc/ssh
cd ..                # one level up: /etc
cd -                 # back to the previous folder: /etc/ssh
cd                   # home (same as cd ~)
ls                   # list the current folder
ls -l                # long format: permissions, owner, size, date
ls -la               # include hidden files (starting with .)
ls -lh               # sizes as K, M, G
ls -lt               # newest first
ls -ltr              # oldest first: the newest end up right above the prompt
ls -ld /etc          # the folder itself, not its contents
tree -L 2 ~          # a picture of the tree, 2 levels deep (sudo apt install tree)
```

**Reading `ls -l`:**

```
-rw-r--r-- 1 youruser youruser  2048 Dec  6 10:15 notes.txt
│└──┬────┘   └──┬───┘ └──┬───┘  └┬─┘ └────┬─────┘ └───┬───┘
│ permissions  owner   group    size  modified     name
└ type: - file, d directory, l link
```

### Working with files and folders

```bash
mkdir projects                   # one folder
mkdir -p lab/docs/2026           # with all missing parents, no error if it exists
touch notes.txt                  # an empty file (or update the date of an existing one)
cp notes.txt notes.bak           # copy a file
cp -r lab lab-copy               # copy a folder with everything inside (-r = recursive)
cp -a lab lab-copy               # the same, keeping dates and permissions: use for backups
mv notes.txt docs/               # move into a folder
mv notes.txt todo.txt            # rename (Linux has no separate rename command)
rm todo.txt                      # delete a file
rm -i *.bak                      # ask before each one
rmdir emptyfolder                # delete an empty folder
rm -r lab-copy                   # delete a folder and everything in it
ln -s /var/log/syslog ~/syslog   # a shortcut (symbolic link)
```

#### Deleting safely

`rm` has **no recycle bin and no undo**. Admins protect themselves with habits:

1. **Look before you delete:** run `ls` with exactly the same pattern first. `ls *.log`, then `rm *.log`.
2. **Use `-i`** when deleting with a pattern, or `-I` (asks once for more than three files).
3. **Never type `rm -rf` with a variable or a path you didn't check.** A space in the wrong place, like `rm -rf / home/old`, deletes from `/`.
4. **Take a snapshot first** in the lab, and a backup at work.
5. **`cp` and `mv` overwrite without asking.** Use `cp -i` and `mv -i` when the target might exist.

### Reading files

| Command | Use it for |
|---|---|
| `cat file` | Short files: prints everything at once |
| `less file` | Long files: scroll with arrows or `Space`, `/word` to search, `n` next match, `G` end, `g` start, `q` quit |
| `head file` / `head -n 20 file` | The first 10 (or 20) lines |
| `tail file` / `tail -n 50 file` | The last 10 (or 50) lines. Logs have the newest lines at the end |
| `tail -f file` | **Follow** a file live: new lines appear as they're written. `Ctrl+C` to stop |
| `less +F file` | Follow like `tail -f`; `Ctrl+C` stops following so you can scroll and search, `F` resumes |
| `wc -l file` | How many lines |
| `file something` | What kind of file it is (text, program, image…), whatever its name says |
| `grep -v '^#' file \| grep -v '^$'` | A config file without comments and empty lines: only what's really set |

Reference: [`man less`](https://manpages.ubuntu.com/manpages/noble/en/man1/less.1.html), [`man tail`](https://manpages.ubuntu.com/manpages/noble/en/man1/tail.1.html).

### Finding files with `find`

```bash
find ~ -name "*.txt"                     # by name, in your home folder
find /etc -iname "*ssh*"                 # case-insensitive
find /var/log -type f -size +10M         # files over 10 MB
find ~ -type f -mtime -1                 # changed in the last 24 hours
find /tmp -type f -mtime +7              # not changed for more than 7 days
find ~/lab -type d                       # only folders
find ~/lab -empty                        # empty files and folders
sudo find / -name "sshd_config" 2>/dev/null   # whole system, hide "Permission denied"
find ~/lab -name "*.tmp" -delete         # delete what it finds: run without -delete first!
```

Always quote the pattern (`"*.txt"`), so the shell passes it to `find` instead of expanding it itself. Reference: [`man find`](https://manpages.ubuntu.com/manpages/noble/en/man1/find.1.html).

### Searching inside files with `grep`

```bash
grep "PasswordAuthentication" /etc/ssh/sshd_config   # lines containing the word
grep -i "error" /var/log/syslog                      # ignore upper/lower case
grep -n "Port" /etc/ssh/sshd_config                  # with line numbers
grep -v "^#" /etc/ssh/sshd_config                    # lines that DON'T match (here: not comments)
grep -c "Failed password" /var/log/auth.log          # only the count
grep -r "192.168.56" /etc 2>/dev/null                # search all files in a folder
grep -rl "192.168.56" /etc 2>/dev/null               # only the names of matching files
grep -E "Failed|Invalid" /var/log/auth.log           # either word (extended patterns)
grep -A 2 -B 1 "error" file                          # 2 lines after and 1 before each match
```

A few pattern characters: `^` start of line, `$` end of line, `.` any one character, `.*` anything. `^$` is an empty line. Reference: [`man grep`](https://manpages.ubuntu.com/manpages/noble/en/man1/grep.1.html).

### Pipelines that answer real questions

Build them **one step at a time**: run the first command, look at the output, add the next `|`, look again.

| Question | Pipeline |
|---|---|
| How many failed SSH logins? | `sudo grep -cE "Failed password\|Invalid user" /var/log/auth.log` |
| Which IP addresses tried? | `sudo grep "Failed password" /var/log/auth.log \| grep -oE "from [0-9.]+" \| sort \| uniq -c \| sort -rn` |
| What fills `/var`? | `sudo du -h --max-depth=1 /var 2>/dev/null \| sort -h \| tail` |
| The 10 biggest files in `/var/log` | `sudo find /var/log -type f -exec du -h {} + \| sort -h \| tail` |
| Top 5 processes by memory | `ps aux --sort=-%mem \| head -6` |
| Is `sshd` running, and as whom? | `ps aux \| grep [s]shd` (the `[s]` hides the `grep` line itself) |
| Who used `sudo` today? | `sudo grep "sudo:" /var/log/auth.log \| grep "COMMAND" \| tail` |
| Which packages are installed with "ssh" in the name? | `apt list --installed 2>/dev/null \| grep ssh` |
| Save a report and see it at the same time | `df -h \| tee ~/lab/logs/disk-$(date +%F).txt` |

`$(date +%F)` puts today's date (`2026-12-06`) into the command: an easy way to give files unique, sortable names.

> **No `/var/log/auth.log`?** On some minimal installs, logs live only in the systemd journal. Use `journalctl -u ssh` (SSH logs) or `journalctl _COMM=sudo` (sudo use) instead, and pipe them the same way. The journal is covered in 1L2.

### Watching the system

```bash
uptime                      # up time, users, load average
nproc                       # number of CPUs, to compare with the load
free -h                     # memory: look at "available"
df -h                       # disk space per filesystem: look at Use%
df -h /                     # only the root filesystem
du -sh ~/lab                # size of one folder
sudo du -h --max-depth=1 /  2>/dev/null | sort -h     # which top-level folder is biggest
top                         # live; P sort by CPU, M by memory, k kill, q quit
htop                        # friendlier; F6 sort, F5 tree, F9 kill, F10 quit
ps aux | less               # all processes, scrollable
pgrep -a yes                # PIDs and command lines of processes called "yes"
kill 12345                  # ask process 12345 to stop
kill -9 12345               # force it, if it ignores the polite request
```

**Reading `htop`:** the bars at the top are CPUs and memory. In the list, sort by `CPU%` or `MEM%`. `S` is the state: `R` running, `S` sleeping (normal), `D` waiting for disk (many `D` processes mean a slow disk), `Z` zombie (finished, waiting for its parent to clean up).

### Making the shell yours

**History:**

| Keys or command | Does |
|---|---|
| `history` | All recent commands with numbers |
| `!42` | Runs command number 42 again |
| `!!` | The last command. `sudo !!` repeats it with `sudo`: the most-used trick in Linux |
| `Ctrl+R` | **Search** history: type part of a command, `Ctrl+R` again for older matches, `Enter` to run, arrow key to edit |
| `Alt+.` | Inserts the last argument of the previous command |

**Aliases** are your own short names for long commands. Add them to the end of `~/.bashrc`, which runs at the start of every interactive shell:

```bash
nano ~/.bashrc
# add at the end:
alias ll='ls -alFh'
alias ..='cd ..'
alias update='sudo apt update && sudo apt upgrade'
alias ports='sudo ss -tulpn'
alias myip='ip -br a'
```

Then load the changes without logging out: `source ~/.bashrc`. Check an alias with `type ll`. Ubuntu already defines a few (`ll`, `la`, `l`): see them with `alias`.

---

## Practice

> Take a snapshot of `lab-ubu-01` before you start, and work over SSH. Write every command you find useful into your cheat sheet as you go (Task 7 collects them).

### Task 1: Find your way around

1. Run `pwd`. Then go to `/`, list it with `ls -l`, and match each folder to the [filesystem table](#the-linux-filesystem).
2. Without searching the internet, find and show:
   - the machine's name (in `/etc`);
   - the netplan file you wrote in 0L1;
   - the SSH server config you changed in 0L1;
   - your public keys allowed to log in (`authorized_keys`);
   - the CPU model and the total memory, from `/proc` (`/proc/cpuinfo`, `/proc/meminfo`).
3. Practise paths. From `/var/log`, go to `/etc/ssh` using a **relative** path only (`../../etc/ssh`), then back with `cd -`, then home with `cd`.
4. Run `ls -la ~`. Which hidden files and folders are there, and what do you think each is for?
5. Use `type` and `which` on `cd`, `ls`, `ll` and `sudo`. Which are programs, which are built-ins, which are aliases?

### Task 2: Build your lab folder

1. Create this structure with **one** `mkdir` command using `-p` and [brace expansion](#wildcards-and-brace-expansion):
   ```
   ~/lab
   ├── docs
   ├── scripts
   ├── logs
   ├── backups
   └── tmp
   ```
   Check it with `tree ~/lab` (install `tree` if needed) or `find ~/lab -type d`.
2. In `~/lab/tmp`, create `report1.txt` … `report5.txt` and `data1.csv` … `data3.csv` with one `touch` command each.
3. Using wildcards:
   - move all `.csv` files to `~/lab/backups`;
   - copy `report1.txt` to `report1.bak`;
   - rename `report5.txt` to `final-report.txt`;
   - `echo` the pattern `report?.txt` to see what it matches, then delete those files with `rm -i`.
4. Copy the SSH server config to your lab for reference: `cp /etc/ssh/sshd_config ~/lab/docs/`. Then delete `~/lab/tmp` and everything in it, following the [safe deleting habits](#deleting-safely).

### Task 3: Read files and follow a log

1. Open `/etc/ssh/sshd_config` in `less`. Search for `PasswordAuthentication` with `/`, jump to the end with `G`, quit with `q`.
2. Show only the active settings of that file, without comments and empty lines (see the last line of the [reading table](#reading-files)). How many settings are actually set?
3. Show the first 5 lines of `/etc/passwd` and the last 20 lines of `/var/log/syslog`.
4. **Watch a login happen.** In SSH session 1, run `sudo tail -f /var/log/auth.log`. From your host (or `lab-ubd-01`), open a new SSH connection to `lab-ubu-01`. Watch the lines appear in session 1. Then try `ssh nosuchuser@192.168.56.10`, and watch again. What does each attempt look like in the log? Stop with `Ctrl+C`.

### Task 4: Find files and text

1. Find every file under `/etc` whose name contains `ssh` (ignore "Permission denied" errors).
2. Find files in `/var/log` bigger than 1 MB, and files in your home folder changed in the last 24 hours.
3. Which files in `/etc` contain `192.168.56`? List only their names.
4. In `/etc/ssh/sshd_config` and the files in `/etc/ssh/sshd_config.d/`, find every line that mentions `Password`, with line numbers.
5. Count the lines in `/etc/passwd`. Each line is one account: how many accounts does the system have? Which ones have `/bin/bash` as their shell (`grep bash /etc/passwd`)?

### Task 5: Pipes and redirection

Build each pipeline step by step, as the [guide](#pipelines-that-answer-real-questions) shows:

1. How many failed SSH login attempts are in the log? From which IP addresses, and how many from each?
2. Which folder in `/var` is the biggest? Which are the three biggest files in `/var/log`?
3. Save `df -h` to `~/lab/logs/disk-<today's date>.txt` with `tee`, then **append** `free -h` to the same file with `>>`. Check the file with `cat`.
4. Run `ls /etc /nosuchfolder > ~/lab/logs/out.txt`. Where did the error go? Now send the output and the errors to two different files, then both into one file.
5. List the 5 processes using the most memory.

### Task 6: sudo, root and processes

1. Run `whoami`, `id` and `sudo -l`. Which groups are you in? Which line in `sudo -l` gives you full rights?
2. Run `sudo whoami`, then `sudo -i`, then `whoami` and `pwd` inside the root shell. What changed in the prompt? Leave with `exit`.
3. **A user without sudo.** Create a test user: `sudo adduser trainee`. Switch to them with `su - trainee`, and try `sudo apt update`. What message do you get? Type `exit`, then find that attempt in `/var/log/auth.log` with `grep`. Remove the user: `sudo deluser --remove-home trainee`.
4. **Find the CPU hog.** In session 1, open `htop`. In session 2, start two busy processes in the background: `yes > /dev/null &` twice. Watch the CPU bars and the load average in `htop`. Find the processes, note their PIDs, and stop one with `kill PID` from session 2 and the other with **F9** in `htop`. Check with `pgrep yes` that both are gone.
5. Record your **baseline**: `uptime`, `free -h` and `df -h /` when the server is idle. Write the numbers in your lab notes.

### Task 7: Your cheat sheet and aliases

1. Create `~/lab/docs/cheatsheet.md` with `nano`. Organise it in sections: *Moving around*, *Files*, *Reading*, *Finding*, *Pipes*, *Processes*, *Help*. Under each, write the commands **you** used in this lesson, with a one-line explanation in your own words. Aim for at least 30 commands.
2. Add at least four [aliases](#making-the-shell-yours) to `~/.bashrc`, load them with `source ~/.bashrc`, and test them. Add them to the cheat sheet too.
3. Use history: find your `tail -f` command from Task 3 with `Ctrl+R` and run it again. Try `sudo !!` after a command that failed because it needed root.
4. Copy the cheat sheet to your host with `scp` (from 0L1): `scp lab-ubu-01:~/lab/docs/cheatsheet.md .`. Keep it next to your lab notes, and keep adding to it for the rest of the course.

### Done when

- [ ] You can name what lives in `/etc`, `/home`, `/var/log`, `/tmp`, `/usr`, `/proc` and `/dev` without looking
- [ ] `~/lab` with `docs`, `scripts`, `logs` and `backups` exists on `lab-ubu-01`, built from the command line
- [ ] You watched your own SSH logins appear live with `tail -f`
- [ ] You can answer "how many failed SSH logins, and from where?" and "what's using the disk?" with one pipeline each
- [ ] You found and stopped a CPU-hungry process with `htop` and `kill`
- [ ] `~/lab/docs/cheatsheet.md` has at least 30 commands, and a copy is on your host
- [ ] Your aliases work after logging in again
- [ ] `lab-ubu-01` has a `0L2-done` snapshot (take it after everything above works)

---

## Q&A: check yourself

1. What's the difference between `/` and `/root`?
2. Where does Linux keep system configuration, and where does it keep logs?
3. You're in `/home/anna/projects`. What's the absolute path of `../docs/plan.txt`?
4. Why are `report.txt` and `Report.txt` different files, and why are spaces in file names a nuisance?
5. What does `ls -ltr` show, and why is it handy in a log folder?
6. What's the difference between `cp -r` and `cp -a`?
7. How do you rename a file in Linux?
8. What happens to a file deleted with `rm`? Name two habits that protect you.
9. `cat`, `less`, `head`, `tail -f`: when do you use which?
10. Which command finds all `.conf` files under `/etc` changed in the last 7 days?
11. What's the difference between `>` and `>>`? What does `2>/dev/null` do?
12. What does a pipe `|` do? Give an example that answers a real question.
13. Why does `uniq -c` usually come after `sort`?
14. What's the difference between `sudo command` and `sudo -i`? Why not just work as root?
15. Where can you see who used `sudo`, and who tried without being allowed?
16. The load average is `4.10 3.95 3.80` on a server with 2 CPUs. Is that a problem?
17. `free -h` shows only 200 MB free of 4 GB. Is the server out of memory?
18. What's the difference between `kill PID` and `kill -9 PID`? Which do you try first?
19. You don't remember the options of `find`. Name three ways to get help without the internet.
20. Where do you put an alias so it works every time you log in?

## Discussion question

A colleague says: "Why bother with the command line? There are web panels and GUIs for everything now." In which situations is the command line better, and in which is a graphical tool better? Think about speed, remote servers, documenting what you did, automation, and the first day at a new job.

---

## Extra tasks for self-study

- **`ncdu`.** Install it (`sudo apt install ncdu`) and run `sudo ncdu /`. Browse the disk usage interactively, like a text-mode WinDirStat. Compare it with your `du | sort` pipeline.
- **`awk` and `cut`.** Print only user names and shells from `/etc/passwd`: `cut -d: -f1,7 /etc/passwd` and `awk -F: '{print $1, $7}' /etc/passwd`. Then list only users with UID 1000 or more: `awk -F: '$3 >= 1000 {print $1}' /etc/passwd`.
- **`watch`.** `watch -n 2 'df -h /; free -h'` refreshes a command every 2 seconds. Use it while you fill the disk with `fallocate -l 1G ~/lab/tmp/big.file`, then delete the file.
- **`xargs`.** Find and act in one line: `find ~/lab -name "*.bak" | xargs ls -l`. When is it better than `find -exec`?
- **`screen` or `tmux`.** Start a long command, disconnect from SSH, reconnect, and get back to it. Essential for updates over unstable connections. Start with `tmux`, `Ctrl+B` then `D` to detach, `tmux attach` to return.
- **Compare with Windows.** On `lab-win-01`, find the PowerShell equivalents of `ls`, `cat`, `grep`, `tail -f`, `ps` and `kill` (hint: `Get-ChildItem`, `Get-Content -Wait`, `Select-String`, `Get-Process`, `Stop-Process`). Add a Windows column to your cheat sheet.
- **Customise the prompt.** Change `PS1` in `~/.bashrc` so the prompt shows the time, or turns red when you're root.

---

## Tips and Tricks (TaT)

### Keyboard shortcuts that save time

| Shortcut | What it does |
|---|---|
| `Tab` / `Tab Tab` | Completes names / shows all options |
| `Ctrl+R` | Searches your command history |
| `Ctrl+A` / `Ctrl+E` | Jump to the start / end of the line |
| `Ctrl+W` | Deletes the word before the cursor |
| `Ctrl+U` / `Ctrl+K` | Deletes everything before / after the cursor |
| `Alt+.` | Inserts the last argument of the previous command |
| `Ctrl+L` | Clears the screen (same as `clear`) |
| `Ctrl+C` | Stops the running command, or cancels the line you're typing |
| `Ctrl+D` | Ends input; on an empty prompt, logs out |
| `Ctrl+Z`, then `bg` or `fg` | Pause a command, continue it in the background or bring it back |
| `Ctrl+S` / `Ctrl+Q` | Freezes / unfreezes the terminal output. If your terminal "hangs" for no reason, try `Ctrl+Q` |

### Useful tricks

| Trick | What it does |
|---|---|
| `sudo !!` | Repeats the last command with `sudo` |
| `cd -` | Jumps back to the previous folder |
| `mkdir -p a/b/c && cd $_` | Creates folders and goes into the last one (`$_` is the last argument) |
| `cp file{,.bak}` | Brace expansion: same as `cp file file.bak`. The fastest backup before editing a config |
| `command \|\| echo "failed"`, `command && echo "ok"` | Run the second command only if the first failed (`\|\|`) or succeeded (`&&`) |
| `> file` | Empties a file without deleting it. Useful for a huge log a program still writes to |
| `less +F /var/log/syslog` | Follow a log, with search and scroll when you press `Ctrl+C` |
| `history \| grep apt` | Find that command you typed last week |
| A space before a command | With Ubuntu's default settings, it isn't saved in history: useful when a command contains a secret |
| `reset` | Fixes a garbled terminal after you `cat` a binary file by accident |

### Fun facts

- **`grep` got its name from an editor command.** In the old Unix editor `ed`, `g/re/p` meant "**g**lobally search for a **r**egular **e**xpression and **p**rint the matching lines". Ken Thompson turned it into a separate tool in the early 1970s.
- **Unix was born in 1969** at Bell Labs, written by Ken Thompson and Dennis Ritchie. Linux, macOS and Android are all its descendants or relatives, which is why `ls`, `cd` and `grep` work on all of them.
- **Ken Thompson's one regret.** Asked what he would change if he redesigned Unix, he reportedly said he would spell the `creat` system call with an "e".
- **Short names saved real effort.** `ls`, `cp`, `mv`, `rm` are short because early Unix users typed on slow, noisy teletype terminals that printed on paper. Every saved letter counted.
- **`/usr` once meant "user".** On early Unix, user home folders lived in `/usr`. When the first disk filled up, system files spilled over into the second disk's `/usr` too, and the name stuck for programs even after home folders moved to `/home`.
- **`cat` is short for "concatenate".** It was made to join files together (`cat part1 part2 > whole`). Printing one file is a side effect that became its main job.
- **The first manual came in 1971.** The *Unix Programmer's Manual* introduced the format `man` pages still use: NAME, SYNOPSIS, DESCRIPTION.

### Just for fun

- **Typo punishment.** `sudo apt install sl`, then type `sl` instead of `ls`: a steam locomotive crosses your screen. Try `sl -F`.
- **Talking cow.** `sudo apt install cowsay fortune-mod`, then `fortune | cowsay`. A pipe in action! Try `cowsay -f tux "Hello from lab-ubu-01"`, and `cowsay -l` for other animals.
- **The Matrix.** `sudo apt install cmatrix`, then `cmatrix`. `q` to quit.
- **Big letters.** `sudo apt install figlet`, then `figlet lab-ubu-01`. Some admins put this in `/etc/motd`, the message everyone sees after logging in, so they always know which server they're on.
- **The calendar.** `sudo apt install ncal`, then `cal -3` shows last, this and next month. `factor 2026` splits a number into primes, and `seq 1 10 | paste -sd+ | bc` adds up 1 to 10 with three tools in a pipe.

### Tip: say it in an interview

Interviewers love candidates with a home lab, but only if they can talk about it. Use your lab as experience: say clearly that it's **your lab**, never pretend it was a production system, and talk about what went wrong and how you fixed it. Problems you solved are worth more than steps you followed.

Use this structure for every answer: **what the task was → what you did → what you learned or would do differently**. Below are typical questions for this lesson, with example answers. Rewrite them in your own words, with your own details: what really happened in *your* lab.

| They ask | You can say |
|---|---|
| "A server is slow. What do you check first?" | "`uptime` for the load average compared with `nproc`, then `htop` sorted by CPU and memory, `free -h` for available memory, and `df -h` for full disks. In my lab I started busy processes on purpose, found them in `htop` and stopped them with `kill`, trying SIGTERM before `-9`." |
| "The disk is full. How do you find what's using it?" | "`df -h` to see which filesystem, then `du -h --max-depth=1` on it, sorted with `sort -h`, and I go down level by level. Usually it's logs in `/var/log` or old files in `/tmp`. I've built that pipeline in my lab." |
| "How would you find out whether someone is trying to break into a server over SSH?" | "Look in `/var/log/auth.log`: `grep` for failed passwords and invalid users, extract the IP addresses, and count them with `sort` and `uniq -c`. I watched my own failed logins appear there live with `tail -f`." |
| "What's the difference between `sudo` and logging in as root?" | "`sudo` runs one command as root and logs who ran what, so there's accountability and less chance of an accident. I tested a user without sudo rights in my lab and found their refused attempt in the auth log." |
| "How do you find a config file when you don't know where it is?" | "`find /etc -iname` with part of the name, or `grep -rl` for a setting I know is inside. And `man 5` for the file format, which usually names the path." |
| "What's a command you use a lot?" | Pick one you really use, and say why: for example `tail -f` on a log while reproducing a problem, or `Ctrl+R` to find commands in history. Mention your cheat sheet: it shows you document as you learn. |

> **Show, don't just tell.** Put your cheat sheet in your lab repository. It's short, readable and shows exactly what you can do in a terminal.

---

## Troubleshooting

### Files and paths

| Problem | Likely cause and fix |
|---|---|
| `No such file or directory` | A typo, wrong upper/lower case, or the wrong folder. Check `pwd`, then use `Tab` to complete the name instead of typing it |
| A file name with spaces "doesn't exist" | The shell split it into two arguments. Use quotes: `cat "my notes.txt"`, or `Tab` completion, which adds the `\` for you |
| `Permission denied` | You're not allowed to read or change that file as your user. If it's a system file you mean to change, use `sudo`. If it's in your home folder, check the owner with `ls -l` (permissions are covered in 1L1) |
| `cp: -r not specified; omitting directory` | You tried to copy a folder without `-r` (or `-a`) |
| `rmdir: failed to remove: Directory not empty` | `rmdir` deletes only empty folders. Check what's inside, then use `rm -r` |
| `Argument list too long` | A wildcard matched too many files (tens of thousands). Use `find … -delete` or `find … \| xargs` instead |
| You deleted something important | No undo: restore your snapshot. At work, the backup. This is why 0A1 is about backups |

### Commands and the terminal

| Problem | Likely cause and fix |
|---|---|
| `command not found` | A typo, the package isn't installed (Ubuntu often suggests which one: `sudo apt install …`), or it's in `/usr/sbin` and needs `sudo` |
| Stuck in a screen with `:` or `(END)` at the bottom | You're in `less` or `man`. Press `q` |
| The terminal doesn't react to typing | You pressed `Ctrl+S`: press `Ctrl+Q`. Or a command is still running: `Ctrl+C` |
| The prompt shows `>` and waits | You opened a quote `"` or `'` and didn't close it. Press `Ctrl+C` and type the command again |
| Strange characters everywhere after `cat` | You printed a binary file. Type `reset` (even if you can't see it) and press `Enter` |
| An alias doesn't work | You didn't `source ~/.bashrc`, or there's a space around `=` (`alias ll = 'ls'` is wrong, `alias ll='ls'` is right) |
| `sudo: unable to resolve host …` | The name in `/etc/hostname` isn't in `/etc/hosts`. Add it to the `127.0.1.1` line in `/etc/hosts` |

### Logs and processes

| Problem | Likely cause and fix |
|---|---|
| `/var/log/auth.log: Permission denied` | Logs with security data need `sudo`, or membership of the `adm` group |
| No `/var/log/auth.log` at all | The system logs only to the journal. Use `journalctl -u ssh` and `journalctl _COMM=sudo` |
| `grep` finds nothing although you see the text | Wrong case (add `-i`), or special characters in the pattern. Put the pattern in single quotes, and try `grep -F` for plain text |
| `kill` does nothing | The process ignores SIGTERM or it's stuck. Wait a few seconds, then `kill -9`. A process in state `D` can't be killed until its disk operation finishes |
| `Operation not permitted` when killing | The process belongs to another user or to root. Use `sudo kill` if you're sure |
| `htop: command not found` | Install it: `sudo apt install htop`, or use `top` |
| `df` shows a full disk but `du` doesn't find the big files | A deleted file is still held open by a running program. `sudo lsof +L1` shows it; restarting that program frees the space |

---

## Answer key (for mentors)

1. `/` is the top of the whole filesystem tree. `/root` is the home folder of the `root` user.
2. Configuration in `/etc`, logs in `/var/log` (and in the systemd journal).
3. `/home/anna/docs/plan.txt`.
4. Linux is case-sensitive, so they're different names. Spaces separate arguments, so a name with spaces must be quoted or escaped, or it becomes several arguments.
5. A long listing sorted by time, oldest first, so the newest files appear last, right above the prompt. In a log folder that's the file being written now.
6. `cp -r` copies a folder recursively. `cp -a` (archive) copies recursively **and** keeps dates, permissions, owners and links: use it for backups.
7. With `mv oldname newname`.
8. It's gone: no recycle bin, no undo. Habits: run `ls` with the same pattern first, use `rm -i` or `-I`, check paths and variables before `rm -rf`, take a snapshot or backup first.
9. `cat` for short files; `less` for long files you want to scroll and search; `head` for the start (for example a CSV header); `tail -f` to follow a log live.
10. `find /etc -name "*.conf" -mtime -7` (with `sudo` and `2>/dev/null` to avoid permission errors).
11. `>` overwrites the file, `>>` appends to it. `2>/dev/null` throws away error messages.
12. It sends one command's output to the next command's input. Example: `sudo grep "Failed password" /var/log/auth.log | wc -l` counts failed SSH logins.
13. `uniq` only merges identical lines that are next to each other; `sort` puts identical lines together first.
14. `sudo command` runs one command as root; `sudo -i` opens a root shell until you exit. Working as root all the time removes the safety net: every typo has full power, and fewer actions are logged per command.
15. In `/var/log/auth.log` (or `journalctl _COMM=sudo`). Refused attempts appear as "user NOT in sudoers".
16. Yes: about 4 processes running or waiting on average with only 2 CPUs, for at least 15 minutes. Processes are waiting for CPU time. Check `htop` for the cause.
17. Not necessarily. Linux uses free memory for disk cache. Look at the **available** column.
18. `kill PID` sends SIGTERM, asking the process to finish cleanly. `kill -9` sends SIGKILL: immediate, no cleanup, possible data loss. Try `kill` first.
19. `find --help`, `man find`, `man -k` with a keyword (also `info find`, and the examples in the man page).
20. In `~/.bashrc` (then `source ~/.bashrc` or log in again).

**Discussion:** the command line is better on remote servers (SSH needs little bandwidth, and many servers have no GUI), for repeatable work (commands can be copied, documented, scripted and reviewed), for working on many servers at once, and for speed once you know it. It's also the same on every Linux system, while GUIs differ. GUIs are better for exploring something new, visual overviews (graphs, dashboards), rare tasks with many options, and for handing simple jobs to less technical colleagues. A good admin uses both, but on day one at a new job, the command line is what works everywhere.
