# Toolkit: The Tools You Use Every Day

> 🚧 **Work in progress.** These guides are drafts under review. Content and steps may still change.

Short setup guides for the tools you use **throughout** the course, not only in one lesson. Each guide takes 30–60 minutes: install the tool, set it up the way the course expects, and learn the daily habits.

The lessons explain **why** (why a password manager, why documentation). The Toolkit shows **how** to use the tool. Do T1, T2, T3 and T5 before or together with the first lesson, [0C1](../0%20-%20Trainee/0C1%20Virtualize%20Everything.md). The others when the **When** column says.

## Guides

| ID | Guide | What you get | When | Time |
|---|---|---|---|---|
| T1 | [KeePassXC: Your Password Database](T1%20KeePassXC%20-%20Your%20Password%20Database.md) | A lab password database: organised, locked automatically, backed up, filling in logins for you | Before 0C1, Task 5 | 30–45 min |
| T2 | [Obsidian: Your Lab Notebook](T2%20Obsidian%20-%20Your%20Lab%20Notebook.md) | A notes vault for the course: lab documentation, lesson notes, runbooks and a lab log, in plain Markdown | Before 0C1 | 45–60 min |
| T3 | [Your Terminal and Remote Access](T3%20Terminal%20and%20Remote%20Access.md) | A comfortable terminal, an SSH config file, saved RDP connections, file copying, checksums | With 0C1 and 0L1 | 45–60 min |
| T4 | [VS Code: Your Editor for Scripts and Configs](T4%20VS%20Code%20-%20Your%20Editor%20for%20Scripts%20and%20Configs.md) | An editor that checks your scripts and edits files directly on your VMs | Before 0A1 | 45–60 min |
| T5 | [draw.io: Network Diagrams](T5%20draw.io%20-%20Network%20Diagrams.md) | A clear, dated diagram of your lab, saved as an editable image that GitHub shows | With 0C1 and 0N1 | 45–60 min |
| T6 | [Wireshark: Seeing Network Traffic](T6%20Wireshark%20-%20Seeing%20Network%20Traffic.md) | Captures of ARP, DNS, TCP, HTTP and HTTPS, and the filters to read them | After 0N1, Levels 1–2 | 1–1.5 h |
| T7 | [Sysinternals: The Windows Admin Toolbox](T7%20Sysinternals%20-%20The%20Windows%20Admin%20Toolbox.md) | Process Explorer, Autoruns, TCPView, Process Monitor, PsExec and BgInfo on your Windows VM | After 0W1, Levels 1–2 | 1–1.5 h |
| T8 | [Bootable USB Drives](T8%20Bootable%20USB%20Drives.md) | A verified installer or rescue USB stick, and how to boot a real computer from it | Before 1C1 (spare PC) | 30–45 min |
| T9 | [nmap: What's Listening on Your Network](T9%20nmap%20-%20What%20Is%20Listening%20on%20Your%20Network.md) | Hosts on your network, open, closed and filtered ports, firewall checks from outside, saved scans to compare | After 0S1, with every firewall change | 1–1.5 h |
| T11 | [VeraCrypt: Encrypted Containers and Drives](T11%20VeraCrypt%20-%20Encrypted%20Containers%20and%20Drives.md) | An encrypted container for notes, scans and off-site backups, opened on Windows, macOS and Linux, from the window or a script | After 0S1, with the off-site copy in 0A1 and 0X | 45–60 min |
| T12 | [Ventoy: Many ISOs on One USB Stick](T12%20Ventoy%20-%20Many%20ISOs%20on%20One%20USB%20Stick.md) | One stick with all your installers and rescue systems, booting with Secure Boot, updated by copying files | After T8, Levels 1–2 | 45–60 min |

**Planned:** T10, a GNS3 guide for building networks of many routers and switches, written together with the Level 2 networking lessons (2N1). For learners heading towards network engineering.

## Tools taught inside the lessons

Some tools are so central that a lesson is built around them. They don't need a separate guide:

| Tool | Where you learn it |
|---|---|
| **VirtualBox** | [0C1 · Virtualize Everything](../0%20-%20Trainee/0C1%20Virtualize%20Everything.md) (installation, VMs, networks, snapshots), then the [Extra Labs](../Extra%20Labs/README.md) for troubleshooting, templates, scripting and more |
| **SSH and SSH keys** | [0L1 · Linux Basics](../0%20-%20Trainee/0L1%20Linux%20Basics.md) |
| **The Linux terminal** | [0L2 · The Linux Command Line](../0%20-%20Trainee/0L2%20The%20Linux%20Command%20Line.md) |
| **GitHub** (repository, issues as tickets) | [0O1 · How IT Support Works](../0%20-%20Trainee/0O1%20How%20IT%20Support%20Works.md) |

## How the two tools work together

```
KeePassXC                         Obsidian
─────────                         ────────
Secrets:                          Everything else:
 passwords, keys,                  what exists, how it's built,
 recovery codes                    how to fix it, what changed

"lab-ubu-01, SSH"  ◄──────────────  "Access: SSH key, user in KeePassXC,
                                      entry 'lab-ubu-01 SSH'"
```

**The one rule:** secrets go **only** into KeePassXC. Your notes say *where* a password is kept, never the password itself. Notes get copied, synced, shared and published (your `homelab` repository in 0O1 and 0X). A password database doesn't.
