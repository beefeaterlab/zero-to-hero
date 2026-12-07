# 0A1 · Your First Script and Your First Backup

> 🚧 **Work in progress.** This lesson is a draft under review. Content, commands and tasks may still change.

| | |
|---|---|
| **Level** | 0 · Trainee |
| **Tracks** | Automation (main) · Monitoring & Backup |
| **Target audience** | Beginners who are comfortable in the Linux terminal and have never written a script |
| **Prerequisites** | [0L1](0L1%20Linux%20Basics.md) (SSH keys) and [0L2](0L2%20The%20Linux%20Command%20Line.md) (`~/lab` folder, pipes, `find`). Two Linux VMs: `lab-ubu-01` (`192.168.56.10`) and `lab-ubd-01` (Ubuntu Desktop from 0L1) |
| **Time** | 7–9 hours (theory 2 h, practice 5–7 h) |
| **You will need** | Nothing new. About 1 GB of free disk space on `lab-ubd-01` for backups |

## Lesson objective

Write your first useful Bash script, step by step, and use it to make a real backup from one machine to another, then prove the backup works by restoring from it.

By the end of this lesson you can:

- explain what a script is, and create, make executable and run one;
- use variables, arguments, quotes, exit codes and `if` in Bash;
- make a script stop safely when something goes wrong;
- create and unpack archives with `tar`, and copy files between machines with `rsync`;
- explain why backups matter, the 3-2-1 rule, and why a snapshot, RAID or a synced folder is not a backup;
- **restore** files from a backup and check that they're complete.

### What you will have at the end

| Result | Used in |
|---|---|
| **`backup-lab.sh`**: a script on `lab-ubu-01` that archives `~/lab`, checks it, copies it to `lab-ubd-01` and keeps the last 7 backups | 1L2 (runs every night with `cron`), the 0X capstone |
| A dedicated **SSH key for the backup**, separate from your personal key | Every automated job that logs in somewhere |
| A **backup log**: `~/lab/logs/backup.log` | Monitoring: "did last night's backup run?" |
| A **tested restore**: you deleted files and got them back | The only proof a backup works |
| A one-page **backup plan** for your lab: what, where, how often, how long to keep, how to restore | 0X capstone, interviews |
| A `0A1-done` snapshot of both VMs | A safe point to return to |

## Before you start

### You should already be able to

- Everything from [0L2](0L2%20The%20Linux%20Command%20Line.md): paths, `cp`, `mv`, `rm`, `find`, pipes, `>>`, reading logs.
- Create an SSH key and copy it to a server ([0L1](0L1%20Linux%20Basics.md#working-with-ssh-keys)).
- Edit files with `nano`.

You **don't** need any programming experience. Each new idea is introduced right before you use it.

### Quick self-check

- [ ] `~/lab` exists on `lab-ubu-01` with `docs`, `scripts`, `logs` and `backups` (0L2, Task 2).
- [ ] `lab-ubd-01` starts, and I know its Host-only IP (`192.168.56.11` if you set it in 0L1, or check with `ip -br a`).
- [ ] Both VMs have a recent snapshot.

## Your lab for this lesson

```
              Host-only network 192.168.56.0/24
   ┌────────────────────────────────┬─────────────────────────────────┐
   │                                │                                 │
 lab-ubu-01  192.168.56.10                                 lab-ubd-01  192.168.56.11
 "the server"                       ── rsync over SSH ──▶  "the backup machine"
 ~/lab               (the data)                            ~/backups/lab-ubu-01/
 ~/lab/scripts/backup-lab.sh                                 lab_2026-12-07_2100.tar.gz
 ~/lab/logs/backup.log                                       lab_2026-12-07_2100.tar.gz.sha256
 ~/.ssh/backup_ed25519 (key)                                 … the last 7
```

In a company, the backup target would be a backup server, a NAS or cloud storage in another building. In the lab, a second VM plays that role.

---

## Theory

Everything you need for this lesson is in this file. **Theory** explains what scripts are, the bits of Bash you need, and how backups work. The **[Step-by-step guide](#step-by-step-guide)** builds the backup script one version at a time, and the **Practice** tasks follow it. Official documentation is linked in every section.

### What a script is

A **script** is a text file full of commands that the shell runs one after another, exactly as if you'd typed them. Anything you can type in the terminal, you can put in a script.

Why admins write scripts:

| Typing by hand | Running a script |
|---|---|
| Different every time, typos happen | Identical every time |
| Lives in your head | Written down: documentation that runs |
| You have to be there | Can run at 3 a.m. by itself (1L2) |
| One machine at a time | The same steps on 1 or 100 machines |

The rule of thumb: **if you do something a third time, script it.**

### Anatomy of a script

**Official documentation:** [`man bash`](https://manpages.ubuntu.com/manpages/noble/en/man1/bash.1.html) · [ShellCheck](https://www.shellcheck.net/)

```bash
#!/usr/bin/env bash                      # 1. shebang: which program runs this file
# hello.sh: says hello                   # 2. comments: what it does, for humans
set -euo pipefail                        # 3. safety settings (explained below)

NAME="${1:-world}"                       # 4. variables, with a default value
echo "Hello, ${NAME}! Today is $(date +%A)."   # 5. commands
```

1. **The shebang** (`#!`) on the very first line tells Linux which interpreter runs the file. `#!/usr/bin/env bash` finds `bash` wherever it's installed. Without it, the file might be run by a different shell.
2. **Comments** start with `#`. Write *why*, not only *what*: the person reading your script in a year is probably you.
3. **Safety settings.** By default, Bash happily continues after an error. In a backup script, that means "the archive failed, but let's delete the old backups anyway". `set -euo pipefail` prevents that:

   | Setting | Means |
   |---|---|
   | `-e` | Stop as soon as a command fails |
   | `-u` | Stop if you use a variable that was never set (catches typos like `$SORUCE`) |
   | `-o pipefail` | A pipe fails if **any** part of it fails, not only the last command |

4. **Variables** hold values. More below.
5. **Commands**: everything you learned in 0L2.

**Running a script:**

```bash
chmod +x hello.sh      # make it executable (once)
./hello.sh             # run it from the current folder; ./ is needed
./hello.sh Anna        # with an argument
bash hello.sh          # also works without chmod +x, useful for testing
```

Why `./`? For safety, Linux looks for commands only in the folders listed in `$PATH` (`echo $PATH`), not in the current folder. `./` says "this one, right here". Scripts you put in `~/.local/bin` or `~/bin` can be run by name from anywhere, because Ubuntu adds those folders to `$PATH` when they exist.

### Variables, quotes and arguments

```bash
SOURCE="$HOME/lab"             # no spaces around =
echo "$SOURCE"                 # use with $
echo "${SOURCE}/docs"          # braces make it clear where the name ends
TODAY=$(date +%F)              # store the output of a command: 2026-12-07
COUNT=$(ls "$SOURCE" | wc -l)
```

| Rule | Why |
|---|---|
| **No spaces around `=`** | `SOURCE = "x"` runs a command called `SOURCE` |
| **Always put variables in double quotes:** `"$SOURCE"` | Without quotes, a value with spaces becomes several arguments: `rm $FILE` with `FILE="my notes"` deletes `my` and `notes` |
| **Double quotes `"…"` expand variables, single quotes `'…'` don't** | `echo "$HOME"` → `/home/you`; `echo '$HOME'` → `$HOME` |
| **UPPER_CASE for settings at the top of a script** | A common convention: easy to find and change |

**Arguments** are the words after the script name:

| Variable | Contains |
|---|---|
| `$0` | The script's own name |
| `$1`, `$2`, … | First, second… argument |
| `$#` | How many arguments were given |
| `"$@"` | All arguments, each kept separate |
| `${1:-default}` | The first argument, or `default` if none was given |

### Exit codes and `if`

Every command ends with an **exit code**: **0 means success**, anything else means failure. `$?` holds the last one:

```bash
ls /etc > /dev/null;  echo $?    # 0
ls /nope 2> /dev/null; echo $?   # 2
```

`if` runs a block depending on whether a command succeeded:

```bash
if ping -c 1 -W 2 192.168.56.11 > /dev/null; then
    echo "Backup machine is reachable"
else
    echo "Backup machine is down" >&2      # >&2 sends the message to stderr
    exit 1                                 # end the script with an error code
fi
```

`[ … ]` (the `test` command) checks files, text and numbers:

| Test | True when |
|---|---|
| `[ -d "$DIR" ]` | `$DIR` exists and is a folder |
| `[ -f "$FILE" ]` | `$FILE` exists and is a normal file |
| `[ -s "$FILE" ]` | the file exists and isn't empty |
| `[ -z "$VAR" ]` | `$VAR` is empty |
| `[ "$A" = "$B" ]` | the texts are equal |
| `[ "$N" -gt 7 ]` | the number is greater than 7 (`-lt`, `-ge`, `-le`, `-eq`, `-ne`) |
| `! command` or `[ ! -d … ]` | the opposite |

Spaces inside `[ ]` matter: `[ -d "$DIR" ]`, never `[-d "$DIR"]`.

Short forms you'll see in scripts: `command && echo ok` (run the second only if the first succeeded), `command || exit 1` (stop if it failed).

### Functions and loops: just enough

A **function** is a named group of commands. You'll use one for logging:

```bash
log() {
    echo "$(date '+%F %T') $*" | tee -a "$LOG"
}
log "Backup started"          # → 2026-12-07 21:00:01 Backup started
```

A **loop** repeats commands for each item:

```bash
for host in lab-ubu-01 lab-ubd-01 lab-win-01; do
    ping -c 1 -W 1 "$host" > /dev/null && echo "$host up" || echo "$host DOWN"
done
```

Loops, functions and error handling get a whole lesson in Level 1 (1A1). For now, this is enough.

### Why backups matter

Data gets lost in many ways, and hardware failure is only one of them:

| Cause | Example | Protects you |
|---|---|---|
| **Human error** | `rm -rf` in the wrong folder, an overwritten file, a deleted email | Backups with history (yesterday's version) |
| **Hardware failure** | A disk dies, a laptop falls | A copy on another device |
| **Ransomware** | Malware encrypts every file it can reach, **including connected backups** | A copy the infected machine **can't** reach or change |
| **Theft, fire, flood** | The office burns down with the server and the backup drive next to it | A copy in **another place** |
| **Software bugs, bad updates** | An update corrupts a database | Backups from before the update |

> **A backup you haven't restored from is only a hope.** Companies discover broken backups on the worst possible day. Testing restores is part of the job, not an extra.

### The 3-2-1 rule

The classic rule for keeping data safe:

- **3** copies of your data: the original plus two backups;
- on **2** different types of storage (for example the server's disk and a NAS, or a NAS and the cloud);
- **1** copy off-site: in another building or in the cloud.

Modern versions add **1** copy that's **offline or immutable** (can't be changed or deleted, even by an admin, for a set time) against ransomware, and **0** errors when you test restores: **3-2-1-1-0**.

### What is *not* a backup

| Thing | Why it isn't a backup |
|---|---|
| **A VM snapshot** | It lives on the same disk as the VM and depends on it. Lose the disk, lose both. It's for "undo", for hours or days, not for keeping (0C1) |
| **RAID** | Two disks with the same data protect against **one disk** dying. Delete a file, and it's deleted on both instantly |
| **A synced folder** (OneDrive, Dropbox, `rsync --delete`) | Deletions and ransomware damage are synced too. Version history helps, but it's limited and controlled by the same account |
| **A copy on the same machine** | Same disk, same malware, same fire |

### Words you'll hear at work

| Term | Means |
|---|---|
| **Full backup** | Everything, every time. Simple, but slow and big |
| **Incremental** | Only what changed since the **last backup of any kind**. Fast and small, but a restore needs the full backup plus every incremental since |
| **Differential** | Everything that changed since the **last full** backup. A restore needs the full plus the latest differential |
| **Retention** | How long backups are kept: "7 daily, 4 weekly, 12 monthly" |
| **RPO** (recovery point objective) | How much data you can afford to lose. Nightly backups mean an RPO of up to 24 hours |
| **RTO** (recovery time objective) | How fast things must work again after a disaster |
| **Restore test** | Actually restoring, and checking the result. Scheduled, documented, repeated |

Your script makes **full** backups with a **retention of 7**. Professional tools like restic, Borg, Veeam or Windows Server Backup add deduplication, encryption and incrementals. You'll meet them in Level 1 (1M2).

### The tools: `tar` and `rsync`

**Official documentation:** [`man tar`](https://manpages.ubuntu.com/manpages/noble/en/man1/tar.1.html) · [`man rsync`](https://manpages.ubuntu.com/manpages/noble/en/man1/rsync.1.html) · [rsync documentation](https://rsync.samba.org/documentation.html) · [Ubuntu Server: backups](https://documentation.ubuntu.com/server/how-to/backups/)

**`tar`** packs many files and folders into **one** file, an *archive*, usually compressed. The name comes from **t**ape **ar**chive.

| Command | Does |
|---|---|
| `tar -czf archive.tar.gz folder` | **C**reate a g**z**ip-compressed archive, **f**ile name follows |
| `tar -tzf archive.tar.gz` | Lis**t** the contents |
| `tar -xzf archive.tar.gz` | E**x**tract into the current folder |
| `tar -xzf archive.tar.gz -C /tmp/restore` | Extract into another folder |
| `tar -czf a.tar.gz -C "$HOME" lab` | Change into `$HOME` first, so the archive contains `lab/…`, not `home/you/lab/…` |
| `--exclude='lab/backups'` | Leave something out |

Add `-v` (verbose) to see each file. Remember: **c**reate, **t**able, e**x**tract.

**`rsync`** copies files locally or over SSH, and only transfers what changed. You met it in [0L1](0L1%20Linux%20Basics.md#copying-files-over-ssh).

| Approach | How | Good for |
|---|---|---|
| **Archive and copy** (this lesson) | `tar` → one dated file → `rsync` it to the backup machine | Simple history: one file per day, easy to verify with a checksum, easy to keep 7 |
| **Mirror** | `rsync -a --delete source/ target/` | A current copy. **Not** a history: a deleted file disappears from the mirror on the next run |

**Checksums** prove a file wasn't damaged on the way: `sha256sum file > file.sha256` creates a fingerprint, `sha256sum -c file.sha256` checks it later. One changed bit, and the check fails.

---

## Step-by-step guide

You'll build `backup-lab.sh` in six versions. Each version works on its own, so you can test as you go. Write it in `~/lab/scripts/` on `lab-ubu-01`.

### Preparing the backup machine

On **`lab-ubd-01`** (Ubuntu Desktop has no SSH server by default):

```bash
sudo apt update && sudo apt install -y openssh-server
mkdir -p ~/backups/lab-ubu-01
ip -br a                       # note the Host-only IP, e.g. 192.168.56.11
```

### A dedicated SSH key for the backup

Your personal key has a passphrase, so a script can't use it unattended. Create a **separate** key just for backups, **without** a passphrase, on **`lab-ubu-01`**:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/backup_ed25519 -N "" -C "backup from lab-ubu-01"
ssh-copy-id -i ~/.ssh/backup_ed25519.pub youruser@192.168.56.11
ssh -i ~/.ssh/backup_ed25519 youruser@192.168.56.11 hostname     # must print lab-ubd-01, no password
```

Add a shortcut to `~/.ssh/config` on `lab-ubu-01`, so the script can just say `backup-target`:

```
Host backup-target
    HostName 192.168.56.11
    User youruser
    IdentityFile ~/.ssh/backup_ed25519
    IdentitiesOnly yes
```

Test: `ssh backup-target hostname`.

> **Why a separate key?** A key without a passphrase is only as safe as the file it's in. Keeping it separate means you can **limit** it (Extra tasks show how to allow only `rsync`) and **revoke** it by deleting one line on the backup machine, without touching your personal key. In a company, backup jobs also run as their own **service account**, not as a person.

### Version 1: an archive with a date

```bash
nano ~/lab/scripts/backup-lab.sh
```

```bash
#!/usr/bin/env bash
# backup-lab.sh: back up ~/lab (version 1: local archive)
set -euo pipefail

STAMP=$(date +%F_%H%M)                          # 2026-12-07_2100
ARCHIVE="/tmp/lab_${STAMP}.tar.gz"

tar -czf "$ARCHIVE" -C "$HOME" --exclude='lab/backups' lab
echo "Created $ARCHIVE"
ls -lh "$ARCHIVE"
```

```bash
chmod +x ~/lab/scripts/backup-lab.sh
~/lab/scripts/backup-lab.sh
tar -tzf /tmp/lab_*.tar.gz | head          # look inside
```

### Version 2: settings, a log and checks

Move everything you might want to change to the top, write a log, and check that the source exists:

```bash
#!/usr/bin/env bash
# backup-lab.sh: back up ~/lab to another machine
# Version 2: settings, logging, checks
set -euo pipefail

# --- Settings ---
SOURCE_PARENT="$HOME"
SOURCE_NAME="lab"
WORK_DIR="/tmp"
LOG="$HOME/lab/logs/backup.log"

# --- Functions ---
log() {
    echo "$(date '+%F %T') $*" | tee -a "$LOG"
}

# --- Checks ---
if [ ! -d "${SOURCE_PARENT}/${SOURCE_NAME}" ]; then
    log "ERROR: ${SOURCE_PARENT}/${SOURCE_NAME} does not exist"
    exit 1
fi

# --- Archive ---
STAMP=$(date +%F_%H%M)
ARCHIVE="${WORK_DIR}/${SOURCE_NAME}_${STAMP}.tar.gz"

log "Backup started: ${SOURCE_PARENT}/${SOURCE_NAME}"
tar -czf "$ARCHIVE" -C "$SOURCE_PARENT" --exclude="${SOURCE_NAME}/backups" "$SOURCE_NAME"
log "Archive created: $ARCHIVE ($(du -h "$ARCHIVE" | cut -f1))"
```

Test it, then break it on purpose: change `SOURCE_NAME` to `nolab` and run again. Does it stop with your error message? Change it back.

### Version 3: a checksum and the copy

Add after the archive part:

```bash
# --- Checksum ---
sha256sum "$ARCHIVE" > "${ARCHIVE}.sha256"
# store only the file name in the checksum file, so it can be checked in another folder
sed -i "s|${WORK_DIR}/||" "${ARCHIVE}.sha256"

# --- Copy to the backup machine ---
TARGET="backup-target"
TARGET_DIR="backups/lab-ubu-01"

rsync -a "$ARCHIVE" "${ARCHIVE}.sha256" "${TARGET}:${TARGET_DIR}/"
log "Copied to ${TARGET}:${TARGET_DIR}/"

# --- Verify on the other side ---
ssh "$TARGET" "cd ${TARGET_DIR} && sha256sum -c $(basename "$ARCHIVE").sha256"
log "Checksum OK on ${TARGET}"

# --- Clean up the local copy ---
rm -f "$ARCHIVE" "${ARCHIVE}.sha256"
```

Move the `TARGET` and `TARGET_DIR` lines up into the *Settings* block, where they belong. Run the script, then on `lab-ubd-01`: `ls -lh ~/backups/lab-ubu-01/`.

Because of `set -e`, if the copy or the checksum fails, the script stops **before** deleting the local archive.

### Version 4: check the target first

Add to the *Checks* block, so the script fails early with a clear message instead of a confusing `rsync` error:

```bash
if ! ssh -o ConnectTimeout=5 "$TARGET" true 2>/dev/null; then
    log "ERROR: cannot reach ${TARGET} over SSH"
    exit 1
fi
```

Test: shut down `lab-ubd-01` and run the script. Then start it again.

### Version 5: keep only the last 7

Add at the end, before the final log line:

```bash
# --- Retention: keep the newest $KEEP backups ---
KEEP=7
ssh "$TARGET" "cd ${TARGET_DIR} && ls -1t ${SOURCE_NAME}_*.tar.gz | tail -n +$((KEEP + 1)) | while read -r old; do rm -f -- \"\$old\" \"\$old.sha256\"; done"
log "Retention: kept the newest ${KEEP} backups"
log "Backup finished OK"
```

Read the pipeline from left to right: list backups newest first (`ls -1t`), skip the first 7 (`tail -n +8`), delete the rest with their checksum files. Move `KEEP=7` up into *Settings*.

Test it without waiting a week: run the script 9 times (`for i in {1..9}; do ~/lab/scripts/backup-lab.sh; sleep 61; done`, the `sleep 61` makes each file name unique), then count the files on `lab-ubd-01`.

### Version 6: arguments and a usage message

Let the user choose what to back up, with `~/lab` as the default:

```bash
SOURCE_PATH="${1:-$HOME/lab}"
SOURCE_PARENT=$(dirname "$SOURCE_PATH")
SOURCE_NAME=$(basename "$SOURCE_PATH")

if [ "${1:-}" = "-h" ] || [ "${1:-}" = "--help" ]; then
    echo "Usage: $0 [folder]   (default: \$HOME/lab)"
    exit 0
fi
```

Replace the old `SOURCE_PARENT` and `SOURCE_NAME` lines with these. Now `./backup-lab.sh ~/Documents` backs up another folder. Keep the target folder per machine, so backups from different sources don't mix (`backups/lab-ubu-01/` already holds the machine name; the archive name holds the folder name).

### The finished script

After all six versions, your script should look roughly like this. Yours may differ in details: that's fine, as long as you understand every line.

```bash
#!/usr/bin/env bash
# backup-lab.sh: archive a folder, copy it to the backup machine, verify, keep the last 7
# Usage: backup-lab.sh [folder]   (default: $HOME/lab)
set -euo pipefail

# --- Settings ---
if [ "${1:-}" = "-h" ] || [ "${1:-}" = "--help" ]; then
    echo "Usage: $0 [folder]   (default: \$HOME/lab)"
    exit 0
fi
SOURCE_PATH="${1:-$HOME/lab}"
SOURCE_PARENT=$(dirname "$SOURCE_PATH")
SOURCE_NAME=$(basename "$SOURCE_PATH")
WORK_DIR="/tmp"
TARGET="backup-target"                 # Host alias in ~/.ssh/config
TARGET_DIR="backups/$(hostname)"
KEEP=7
LOG="$HOME/lab/logs/backup.log"

# --- Functions ---
log() {
    echo "$(date '+%F %T') $*" | tee -a "$LOG"
}

# --- Checks ---
if [ ! -d "$SOURCE_PATH" ]; then
    log "ERROR: $SOURCE_PATH does not exist"
    exit 1
fi
if ! ssh -o ConnectTimeout=5 "$TARGET" true 2>/dev/null; then
    log "ERROR: cannot reach ${TARGET} over SSH"
    exit 1
fi

# --- Archive ---
STAMP=$(date +%F_%H%M)
ARCHIVE="${WORK_DIR}/${SOURCE_NAME}_${STAMP}.tar.gz"
log "Backup started: $SOURCE_PATH"
tar -czf "$ARCHIVE" -C "$SOURCE_PARENT" --exclude="${SOURCE_NAME}/backups" "$SOURCE_NAME"
log "Archive created: $ARCHIVE ($(du -h "$ARCHIVE" | cut -f1))"

# --- Checksum ---
sha256sum "$ARCHIVE" > "${ARCHIVE}.sha256"
sed -i "s|${WORK_DIR}/||" "${ARCHIVE}.sha256"

# --- Copy and verify ---
ssh "$TARGET" "mkdir -p ${TARGET_DIR}"
rsync -a "$ARCHIVE" "${ARCHIVE}.sha256" "${TARGET}:${TARGET_DIR}/"
ssh "$TARGET" "cd ${TARGET_DIR} && sha256sum -c --quiet $(basename "$ARCHIVE").sha256"
log "Copied and verified on ${TARGET}:${TARGET_DIR}/"
rm -f "$ARCHIVE" "${ARCHIVE}.sha256"

# --- Retention ---
ssh "$TARGET" "cd ${TARGET_DIR} && ls -1t ${SOURCE_NAME}_*.tar.gz | tail -n +$((KEEP + 1)) | while read -r old; do rm -f -- \"\$old\" \"\$old.sha256\"; done"
log "Retention: kept the newest ${KEEP}"
log "Backup finished OK"
```

Check it with **ShellCheck**, a tool that finds common Bash mistakes: `sudo apt install shellcheck`, then `shellcheck ~/lab/scripts/backup-lab.sh`. Read each warning and fix what you understand.

### Restoring

A restore always goes to a **separate folder first**, never straight over the live data. That way you can compare before you overwrite anything.

```bash
# On lab-ubu-01: which backups exist?
ssh backup-target "ls -lht backups/lab-ubu-01/"

# Fetch the one you want, and check it
mkdir -p /tmp/restore && cd /tmp/restore
rsync -a "backup-target:backups/lab-ubu-01/lab_2026-12-07_2100.tar.gz*" .
sha256sum -c lab_2026-12-07_2100.tar.gz.sha256

# Look inside, then extract
tar -tzf lab_2026-12-07_2100.tar.gz | less
tar -xzf lab_2026-12-07_2100.tar.gz

# Compare with the live folder
diff -r /tmp/restore/lab ~/lab --exclude=backups && echo "Identical"

# Restore one file, or everything that's missing
cp -i /tmp/restore/lab/docs/cheatsheet.md ~/lab/docs/
```

When you're done, delete `/tmp/restore`.

---

## Practice

> Take snapshots of `lab-ubu-01` and `lab-ubd-01` before you start.

### Task 1: Your first scripts

1. Create `~/lab/scripts/hello.sh` from the [anatomy example](#anatomy-of-a-script). Run it without `chmod +x` (`bash hello.sh`), then make it executable and run it as `./hello.sh` and with your name as an argument.
2. Run it as `hello.sh` (without `./`). Why doesn't that work? Make it work by copying it to `~/.local/bin` (create the folder, then log out and in again so Ubuntu adds it to `$PATH`).
3. Write `~/lab/scripts/sysinfo.sh` that prints, with a heading for each: the hostname, the date, `uptime`, free memory (`free -h`), root disk usage (`df -h /`) and the Host-only IP. Save its output to `~/lab/logs/sysinfo-<date>.txt` using a variable for the date.
4. Experiment with quotes: create a file called `my notes.txt`, set `F="my notes.txt"`, and compare `ls $F` with `ls "$F"`. Then compare `echo "$HOME"` and `echo '$HOME'`.
5. Experiment with exit codes: run `ls /etc; echo $?` and `ls /nope; echo $?`. Write a 5-line script that pings `192.168.56.11` once and prints "up" or "DOWN" with `if`.

### Task 2: Prepare the backup

1. Prepare `lab-ubd-01` ([guide](#preparing-the-backup-machine)): SSH server, the `~/backups/lab-ubu-01` folder, its IP.
2. Create the **backup key** on `lab-ubu-01`, copy it to `lab-ubd-01`, and add the `backup-target` entry to `~/.ssh/config` ([guide](#a-dedicated-ssh-key-for-the-backup)).
3. Confirm `ssh backup-target hostname` works without any password or passphrase.
4. Practise `tar` by hand: archive `~/lab/docs`, list its contents, extract it into `/tmp/test`, and compare with `diff -r`. Then create a checksum with `sha256sum`, change one character in the archive's copy (`echo x >> copy.tar.gz`), and see the check fail.

### Task 3: Build the backup script

1. Build `backup-lab.sh` version by version, from [Version 1](#version-1-an-archive-with-a-date) to [Version 6](#version-6-arguments-and-a-usage-message). Run and test **after each version**.
2. After each version, write one line in `~/lab/docs/backup-notes.md`: what you added and what you tested.
3. Run `shellcheck` on the finished script and fix the warnings.
4. Read `~/lab/logs/backup.log`. Does it tell you clearly when each backup ran and whether it succeeded?

### Task 4: Make it fail, safely

A good script fails loudly and does no damage. Test each case and check the log and the exit code (`echo $?`) after each:

1. Back up a folder that doesn't exist: `./backup-lab.sh /nope`.
2. Shut down `lab-ubd-01` and run the script.
3. Block the target: on `lab-ubd-01`, make the backup folder read-only (`chmod a-w ~/backups/lab-ubu-01`), run the script, then undo it (`chmod u+w …`). Was the local archive in `/tmp` deleted, or kept?
4. Remove `set -euo pipefail` from a **copy** of the script and repeat case 3. What's different? Why is that dangerous?

### Task 5: Retention

1. Run the script enough times to have at least 9 backups (see [Version 5](#version-5-keep-only-the-last-7)).
2. Check on `lab-ubd-01`: are exactly 7 archives and 7 checksum files left? Are they the newest ones?

### Task 6: The restore test

1. Simulate a disaster on `lab-ubu-01`: delete `~/lab/docs/cheatsheet.md` and one whole folder, for example `~/lab/scripts/` except `backup-lab.sh` (copy that somewhere safe first, or you'll restore it from the backup too!).
2. Restore from the **newest** backup, following the [restore guide](#restoring): fetch, verify the checksum, extract to `/tmp/restore`, compare, copy back.
3. Time yourself from "disaster" to "files back". That's your **RTO** for this kind of incident. Write it down.
4. Restore an **older** version of a file: change a line in `cheatsheet.md`, run a backup, then get the version from the backup before.

### Task 7: Your backup plan

Write `~/lab/docs/backup-plan.md`, one page, with:

| Question | Your answer |
|---|---|
| What is backed up? | `~/lab` on `lab-ubu-01` |
| Where to? | |
| How often? | By hand for now; nightly from 1L2 |
| How long is it kept? (retention) | |
| How do I know it worked? | |
| How do I restore? | Link to the steps |
| When was the last restore test, and how long did it take? | |
| What would I lose if `lab-ubu-01` died right now? (RPO) | |
| Does this follow 3-2-1? What's missing? | |

Take a `0A1-done` snapshot of both VMs.

### Done when

- [ ] `hello.sh` and `sysinfo.sh` run from `~/lab/scripts`
- [ ] `ssh backup-target` works with the dedicated backup key, without a password
- [ ] `backup-lab.sh` archives, checksums, copies, verifies and keeps the newest 7, and logs every step
- [ ] The script stops with a clear message when the source is missing or the target is down
- [ ] You restored deleted files **and** an older version of a file, and compared them
- [ ] `backup-plan.md` answers every question, including your measured restore time
- [ ] Both VMs have a `0A1-done` snapshot

---

## Q&A: check yourself

1. What is a shebang, and what happens without one?
2. Why do you run a script as `./script.sh` and not just `script.sh`?
3. What does `set -euo pipefail` do? Give an example of damage it prevents.
4. Why must variables be in double quotes? Give an example where missing quotes cause harm.
5. What's the difference between `"$HOME"` and `'$HOME'`?
6. What does `${1:-default}` mean?
7. What does exit code 0 mean? How do you see the exit code of the last command?
8. Why does the backup use a separate SSH key without a passphrase? What are the risks, and how do you reduce them?
9. What does `tar -czf`, `tar -tzf` and `tar -xzf` do?
10. What's the difference between an archive backup and an `rsync --delete` mirror?
11. Why does the script create a checksum, and where is it checked?
12. Explain the 3-2-1 rule. What does the extra "1-0" add?
13. Why isn't a VM snapshot a backup? Why isn't RAID?
14. What's the difference between full, incremental and differential backups?
15. What do RPO and RTO mean? What's your lab's RPO with backups by hand, once a day?
16. Why do you restore into a separate folder first?
17. Your backups have run every night for a year without errors. Are they good?

## Discussion question

A small company's owner says: "We have everything on OneDrive, and the server has two mirrored disks. We don't need backups." What would you answer? Which risks are covered by what they have, and which aren't? What's the cheapest way to close the gaps?

---

## Extra tasks for self-study

- **Back up `/etc` too.** System configuration needs `sudo` to read. Write a second script, or extend yours, that archives `/etc` with `sudo tar`. Why does the archive then belong to `root`, and how do you deal with it?
- **Lock down the backup key.** On `lab-ubd-01`, in `~/.ssh/authorized_keys`, put `restrict,from="192.168.56.10"` in front of the backup key's line. Now the key works only from `lab-ubu-01` and can't open a terminal with port forwarding or agent forwarding. Test that the script still works. (Going further, a forced command can allow *only* `rsync`: look up `rrsync` in `man rsync`.)
- **Preview scheduling.** Run `crontab -e` on `lab-ubu-01` and add `0 21 * * * $HOME/lab/scripts/backup-lab.sh > /dev/null 2>&1`. Tomorrow, check the log. (`cron` is covered properly in 1L2.)
- **Mirror vs archive.** Mirror `~/lab` with `rsync -a --delete ~/lab/ backup-target:mirror/lab/`. Delete a file locally and run it again. What happened to the copy? Now add `--backup --backup-dir=../deleted-$(date +%F)` and repeat.
- **Windows.** On `lab-win-01`, copy a folder with `robocopy C:\Users\labuser\Documents C:\Backup\Documents /MIR /LOG:C:\Backup\robocopy.log`. What does `/MIR` do, and how is it like `rsync --delete`? Reference: [`robocopy`](https://learn.microsoft.com/windows-server/administration/windows-commands/robocopy). Also look at [Windows Backup](https://support.microsoft.com/windows/back-up-your-windows-pc-87a81f8a-78fa-456e-b521-ac0560e32338): what does it back up, and where to?
- **An email when it fails.** Not yet: you'll learn to send alerts in the monitoring lessons. For now, think about it: how would you notice that the backup hasn't run for a week?

---

## Tips and Tricks (TaT)

### Keyboard shortcuts that save time

| Shortcut or command | What it does |
|---|---|
| `Ctrl+O`, `Ctrl+X` in nano | Save, exit. Then run the script with `↑` and `Enter` |
| `Alt+Shift+3` in nano (or `nano -l`) | Line numbers: error messages say "line 42" |
| `bash -n script.sh` | Checks the syntax without running anything |
| `bash -x script.sh` | Runs the script and prints every command before it runs, with variables filled in. The best debugging tool there is |
| `!!` and `↑` | Re-run the last command after fixing the script |

### Useful tricks

| Trick | What it does |
|---|---|
| `date +%F_%H%M` | `2026-12-07_2100`: file names that sort by date automatically |
| `set -x` / `set +x` inside a script | Turn command tracing on and off for one section only |
| `trap 'log "ERROR on line $LINENO"' ERR` | Logs the line number of whatever command failed (with `set -e`) |
| `command -v rsync >/dev/null \|\| { echo "rsync missing"; exit 1; }` | Check that a tool exists before using it |
| `tar -czf - folder \| ssh host "cat > backup.tar.gz"` | Archive straight to another machine, without a local copy |
| `du -sh ~/lab` before backing up | Know how big it will be before you fill a disk |
| `ls -lt backups/ \| head -3` | The newest backups, to check last night's run |
| `diff -rq folder1 folder2` | Only the names of files that differ, not the details |

### Fun facts

- **Toy Story 2 was almost lost to `rm -rf`.** In 1998, a command at Pixar started deleting the film's files. The backups turned out not to work. The film was saved because the supervising technical director had a copy on her computer at home, where she'd been working after having a baby.
- **GitLab lost production data live on the internet.** In January 2017, an engineer deleted a database directory on the wrong server. Of five backup methods, none worked as expected. GitLab streamed the recovery publicly and lost about six hours of data. Their honest write-up is still studied by admins.
- **`#!` is called a "shebang"**, from "hash" (or "sharp", `#`) and "bang" (`!`). Dennis Ritchie added support for it to Unix around 1980.
- **Bash is a pun.** It stands for **B**ourne **A**gain **SH**ell: a replacement for the Bourne shell (`sh`) by Stephen Bourne. Brian Fox wrote it for the GNU project in 1989.
- **`tar` is older than most admins.** It appeared in Unix in 1979 to write files to magnetic tape. Tape is still widely used for backups today, because it's cheap, lasts for decades, and is offline when it sits on a shelf.
- **`rsync` came from a PhD.** Andrew Tridgell (who also created Samba) designed the rsync algorithm in 1996: it finds what changed in a file without sending the whole file over the network.
- **31 March is World Backup Day**, the day before April Fools' Day. Don't be a fool: test a restore.

### Just for fun

- **Make your script talk.** If you installed `cowsay` in 0L2, end your script with `cowsay "Backup done: $(du -h "$ARCHIVE" | cut -f1)"` (before the archive is deleted). Remove it before 1L2, when the script runs unattended.
- **A progress bar.** `sudo apt install pv`, then `tar -cf - ~/lab | pv | gzip > /tmp/test.tar.gz`. Watch the data flow.
- **How small can it get?** Compare `gzip` (`-z`), `bzip2` (`-j`) and `xz` (`-J`) on the same folder: `tar -cJf`, `tar -cjf`. Time them with `time`. Which is smallest? Which is fastest? Why do most backups use the fast one?
- **The countdown.** Write a script that counts down from 10 with `sleep 1` and then prints "Lift off!". Then make it take the starting number as an argument.

### Tip: say it in an interview

Interviewers love candidates with a home lab, but only if they can talk about it. Use your lab as experience: say clearly that it's **your lab**, never pretend it was a production system, and talk about what went wrong and how you fixed it. Problems you solved are worth more than steps you followed.

Use this structure for every answer: **what the task was → what you did → what you learned or would do differently**. Below are typical questions for this lesson, with example answers. Rewrite them in your own words, with your own details: what really happened in *your* lab.

| They ask | You can say |
|---|---|
| "Have you written any scripts?" | "Yes, a Bash backup script for my lab: it archives a folder, makes a checksum, copies it to a second machine over SSH with a dedicated key, verifies the checksum there, and keeps the newest seven. It logs every step and stops on any error with `set -euo pipefail`. I tested it failing on purpose, for example with the target machine down." |
| "How do you know a backup works?" | "By restoring from it. I deleted files in my lab, restored them from the backup into a separate folder, compared them with `diff`, and timed it. A backup that hasn't been restored is just a hope." |
| "What's the 3-2-1 rule?" | "Three copies, on two types of storage, one off-site. Today I'd add one offline or immutable copy against ransomware, and zero errors in restore tests. My lab has two copies on separate VMs, so the off-site copy is what's missing, and I know it." |
| "Is a snapshot a backup?" | "No. It depends on the same disk as the VM, so if the disk is lost, both are. I use snapshots as an undo button before changes, and real backups on another machine for keeping." |
| "What are RPO and RTO?" | "RPO is how much data you can afford to lose, RTO is how fast you must be running again. In my lab, with nightly backups, the RPO is up to a day, and I measured my restore time at a few minutes." |
| "How would you automate a task that runs on a schedule?" | "Write it as a script that's safe to run unattended: settings at the top, clear logging, a non-zero exit code on failure, and a key or service account of its own. Then schedule it with cron or Task Scheduler and monitor the log." |

> **Show, don't just tell.** Put `backup-lab.sh` and your `backup-plan.md` in your lab repository. Reviewers can read the script in two minutes, and it shows more than any certificate.

---

## Troubleshooting

### Running scripts

| Problem | Likely cause and fix |
|---|---|
| `Permission denied` when running `./script.sh` | Not executable: `chmod +x script.sh` |
| `command not found` when running `script.sh` | The current folder isn't in `$PATH`: use `./script.sh`, or put it in `~/.local/bin` |
| `bad interpreter: /bin/bash^M` | The file has Windows line endings (written in a Windows editor). Fix: `sed -i 's/\r$//' script.sh` |
| `unbound variable` | `set -u` caught a variable that was never set. Usually a typo in its name, or `$1` used without a default: use `${1:-}` |
| `[: missing ]` or `[: too many arguments` | Missing spaces inside `[ ]`, or a variable without quotes |
| `syntax error near unexpected token` | A missing `then`, `fi`, `do`, `done` or quote. `bash -n script.sh` and `shellcheck` find the line |
| The script stops with no message | `set -e` stopped it at a failing command. Run with `bash -x script.sh` to see the last command |

### SSH and copying

| Problem | Likely cause and fix |
|---|---|
| `ssh: connect to host … port 22: Connection refused` | No SSH server on `lab-ubd-01`: `sudo apt install openssh-server` |
| The script asks for a passphrase or password | The script uses your personal key, not the backup key. Check `IdentityFile` and `IdentitiesOnly yes` in `~/.ssh/config`, and `ssh -v backup-target` |
| `Host key verification failed` | First connection, or `lab-ubd-01` was reinstalled. Connect once by hand with `ssh backup-target` and confirm the fingerprint |
| `rsync: command not found` on the remote side | Install `rsync` on **both** machines |
| `sha256sum: … No such file or directory` on the target | The checksum file contains the full `/tmp/…` path. The `sed` line in Version 3 removes it |

### Backups and restores

| Problem | Likely cause and fix |
|---|---|
| `tar: Removing leading '/' from member names` | You archived an absolute path. Harmless, but use `-C parent folder` as in the script, so archives restore cleanly anywhere |
| The archive contains `home/you/lab/…` instead of `lab/…` | Same cause: use `-C "$HOME" lab` |
| Retention deleted nothing | Fewer than 8 backups, or file names don't match `${SOURCE_NAME}_*.tar.gz`. Run the `ls -1t …` part by hand on the target |
| Backups pile up in `/tmp` on `lab-ubu-01` | The copy failed and the script stopped before the clean-up, as it should. Fix the cause, then delete the leftovers |
| Disk full on `lab-ubd-01` | Lower `KEEP`, exclude big folders, or give the VM a bigger disk. `df -h` and `du -sh ~/backups/*` |
| `diff` after a restore shows differences | Files changed after the backup was made. That's expected for live data. Compare against what you know the content was |

---

## Answer key (for mentors)

1. The first line, `#!/usr/bin/env bash`, naming the interpreter. Without it, the file is run by whatever shell starts it, which may not understand Bash syntax.
2. For safety, the shell only looks for commands in the `$PATH` folders, not the current folder. `./` gives the exact location.
3. `-e` stops on the first failing command, `-u` stops on unset variables, `pipefail` makes a pipe fail if any part fails. Example: without it, a failed copy would be followed by deleting the local archive, or a typo in a variable would turn `rm -rf "$DIR/"*` into `rm -rf /*`.
4. Without quotes, a value with spaces is split into several words. `rm $FILE` with `FILE="my notes.txt"` tries to delete `my` and `notes.txt`.
5. Double quotes expand variables (`/home/you`); single quotes keep the text literally (`$HOME`).
6. The first argument, or `default` if no first argument was given.
7. Success. `echo $?`.
8. A script running unattended can't type a passphrase. Risk: anyone who gets the file can log in to the backup machine. Reduce it: a separate key used only for this, file permissions `600`, `restrict` and `from=` in `authorized_keys`, a forced command, a dedicated backup user, and easy revocation.
9. Create a gzip archive; list its contents; extract it.
10. The archive approach keeps separate dated copies, so older versions survive. A mirror only reflects the current state: deletions and damage are copied over at the next run.
11. To prove the file arrived undamaged. It's created on the source and checked on the backup machine after the copy (and again before a restore).
12. Three copies, two types of storage, one off-site. 1: one offline or immutable copy (against ransomware and admin mistakes); 0: zero errors in restore tests.
13. A snapshot depends on the VM's own disk files: lose the disk, lose the snapshot. RAID copies every change instantly, including deletions and encryption by ransomware.
14. Full: everything. Incremental: changes since the last backup of any kind (small, but restore needs the whole chain). Differential: changes since the last full (grows each day, restore needs full + latest differential).
15. RPO: maximum acceptable data loss, measured in time. RTO: maximum acceptable time to restore service. Daily backups: an RPO of up to 24 hours.
16. To check and compare the backup before overwriting anything. If the backup is wrong or older than expected, live data is still intact.
17. Not necessarily. "No errors" only means the script ran. Only a restore test shows that the data is complete and usable.

**Discussion:** OneDrive syncs deletions and ransomware damage (version history and the recycle bin help, but are limited in time and controlled by the same accounts). Mirrored disks protect only against one disk failing: not against deletion, corruption, ransomware, theft or fire. Gaps: no independent copy, no off-site copy of the server, no offline copy, no restore tests. Cheapest fixes: a backup of Microsoft 365 data to an independent service, a nightly backup of the server to a NAS or external disks rotated off-site, or a cloud backup with immutability, plus a restore test every quarter.
