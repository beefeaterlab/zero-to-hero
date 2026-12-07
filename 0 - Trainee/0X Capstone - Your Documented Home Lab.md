# 0X · Capstone: Your Documented Home Lab

> 🚧 **Work in progress.** This lesson is a draft under review. Content, commands and tasks may still change.

| | |
|---|---|
| **Level** | 0 · Trainee: final project |
| **Tracks** | All: Linux · Windows · Networking · Identity · Cloud & virtualization · Automation · Monitoring & backup · Security · Operations |
| **Target audience** | Everyone who has finished the Level 0 lessons |
| **Prerequisites** | All Level 0 lessons: [0C1](0C1%20Virtualize%20Everything.md), [0L1](0L1%20Linux%20Basics.md), [0L2](0L2%20The%20Linux%20Command%20Line.md), [0W1](0W1%20Windows%20Basics.md), [0N1](0N1%20How%20Networks%20Work.md), [0A1](0A1%20Your%20First%20Script%20and%20Your%20First%20Backup.md), [0S1](0S1%20Staying%20Safe.md), [0O1](0O1%20How%20IT%20Support%20Works.md) |
| **Time** | 10–15 hours, spread over one or two weeks |
| **You will need** | Your lab, your `homelab` repository from 0O1, about 25 GB of free disk space for one temporary VM, and a friend for the break-fix challenge and your presentation |

## Lesson objective

Bring everything from Level 0 together into **one lab you can prove works**: every requirement checked, gaps fixed through tickets, a server rebuilt from your own documentation and backups, problems someone else caused found and fixed, and the whole thing presented as a portfolio you can show an employer.

There's no new theory in this lesson. It's the test of everything before it, and the lab you finish with is the foundation for Level 1.

By the end of this capstone you can:

- check a set of systems against written requirements, with scripts and checklists;
- rebuild a server from documentation and restore its data from backup, and measure how long it takes;
- diagnose problems you didn't cause and don't know in advance;
- review documentation and a repository for completeness and for secrets;
- present your lab clearly in two minutes, and answer questions about it.

### What you will have at the end

| Result | Used in |
|---|---|
| A **lab that passes every requirement**, proven by two self-check scripts | The base for all Level 1 lessons |
| A **rebuild runbook** that you tested by building `lab-ubu-02` from scratch, with your measured rebuild and restore time | 1L2, 1M2 (backups at scale), interviews |
| **Break-fix tickets**: three problems someone else caused, diagnosed and documented | Interviews: your best troubleshooting stories |
| A **reviewed `homelab` repository**: README, diagram, docs, tickets, scripts, no secrets. Public if you decide so | Your CV and portfolio |
| A one-page **lab summary** and a **two-minute presentation** you've given out loud | Job interviews |
| A **Level 0 retrospective** with your skills self-assessment | Planning Level 1 |
| A `0X-done` snapshot of every VM | The starting point for Level 1 |

## Before you start

### You should already have

- [ ] Every lesson's "Done when" list complete, from 0C1 to 0O1.
- [ ] A recent snapshot of every VM.
- [ ] Your KeePassXC lab database, with a backup copy.
- [ ] Your private `homelab` repository with labels, a ticket template and a README (0O1).

If a lesson isn't finished, go back and finish it first. The capstone checks it anyway.

### How this capstone is assessed

There's no exam. You assess yourself with the **requirements table**, the **self-check scripts** and the **rubric** at the end (in the [Answer key](#answer-key-for-mentors)). If you have a mentor, they use the same rubric. A requirement counts only when you can **show** it working, not when you remember doing it.

## Your lab at the end of Level 0

```
   Internet
      │
 Home router (NAT, DHCP, DNS, Wi-Fi)
      │
 Host ── KeePassXC lab database (+ backup) ── GitHub: homelab repository
      │
      │ VirtualBox
      ├── NAT ─────────────────────────────── internet for every VM
      └── Host-only 192.168.56.0/24
            ├── host        192.168.56.1     SSH and RDP client
            ├── lab-ubu-01  192.168.56.10    Ubuntu Server: key-only SSH, ufw, unattended-upgrades,
            │                                ~/lab, backup-lab.sh ──▶ lab-ubd-01
            ├── lab-ubd-01  192.168.56.11    Ubuntu Desktop: workstation, backup target
            ├── lab-ubu-02  192.168.56.12    temporary: rebuilt from your runbook (Task 3)
            └── lab-win-01  192.168.56.20    Windows 11: labuser (RDP, NLA), labadmin, Defender, firewall
```

---

## The requirements

This is the definition of "done" for Level 0. Each row says where it was taught and how to prove it.

| # | Requirement | From | How to prove it |
|---|---|---|---|
| **Virtualization** | | | |
| R1 | Every VM follows the naming scheme `lab-<os>-<nn>`, inside VirtualBox **and** as its hostname | 0C1 | `hostname` / `$env:COMPUTERNAME` matches the VM name |
| R2 | Every VM has NAT (adapter 1) and Host-only (adapter 2) | 0C1 | VirtualBox settings; `ip -br a`, `ipconfig` |
| R3 | Every VM has a recent named snapshot, and you can explain why it isn't a backup | 0C1, 0A1 | Snapshot list in VirtualBox |
| **Linux** | | | |
| R4 | `lab-ubu-01` has the static IP `192.168.56.10/24`, with exactly one default gateway (via NAT) | 0L1, 0N1 | Self-check script |
| R5 | SSH to `lab-ubu-01` with keys only: password and root logins off | 0L1 | Self-check script, and a refused password login |
| R6 | `~/lab` with `docs`, `scripts`, `logs`, `backups`; your cheat sheet and aliases | 0L2 | Self-check script |
| **Windows** | | | |
| R7 | `lab-win-01` has the static IP `192.168.56.20/24`, the Host-only network is **Private**, ping is allowed | 0W1 | Self-check script, `ping` from `lab-ubu-01` |
| R8 | `labuser` (standard) can RDP with NLA through *Remote Desktop Users*; `labadmin` is the admin | 0W1 | Self-check script, an RDP login as `labuser` |
| **Networking** | | | |
| R9 | A dated network diagram and inventory covering the home network and every lab machine | 0N1 | In the repository |
| **Automation and backup** | | | |
| R10 | `backup-lab.sh` backs up `~/lab` to `lab-ubd-01`, verifies it, keeps 7, logs; a backup ran in the last 48 hours | 0A1 | Self-check script, the backup log |
| R11 | A restore has been tested and timed, and documented in the backup plan | 0A1 | `backup-plan.md`, and Task 3 of this capstone |
| **Security** | | | |
| R12 | All VMs fully updated; no restart pending; unattended-upgrades on `lab-ubu-01` | 0S1 | Self-check scripts, update log |
| R13 | `ufw` on `lab-ubu-01`: deny incoming, allow SSH only | 0S1 | Self-check script |
| R14 | Defender on `lab-win-01`: real-time and tamper protection on; firewall on in every profile | 0S1 | Self-check script |
| R15 | All lab passwords generated and stored in KeePassXC, which has a backup; 2FA on your email and GitHub | 0S1 | KeePassXC Health Check; your account settings |
| **Operations** | | | |
| R16 | The `homelab` repository has a README (overview, diagram, inventory, naming scheme, access without secrets, backups, security baseline, change log), docs, closed tickets, and **no secrets** | 0O1 | Task 5 of this capstone |

---

## Step-by-step guide

### The self-check script for `lab-ubu-01`

Save it as `~/lab/scripts/check-lab.sh` on `lab-ubu-01`. It doesn't change anything: it only reads and reports. Read it before you run it: you know every command in it from Level 0.

```bash
#!/usr/bin/env bash
# check-lab.sh: checks lab-ubu-01 against the Level 0 capstone requirements.
# Read-only: it changes nothing. Run as your normal user: bash check-lab.sh
set -uo pipefail          # no -e: a failed check must not stop the script

pass=0; fail=0
check() {                 # usage: check "description" command [args...]
    local desc="$1"; shift
    if "$@" > /dev/null 2>&1; then
        echo "PASS  $desc"; pass=$((pass + 1))
    else
        echo "FAIL  $desc"; fail=$((fail + 1))
    fi
}

sudo -v || { echo "This script needs sudo for some checks."; exit 1; }

echo "== Identity and network =="
check "R1  hostname is lab-ubu-01"                 test "$(hostname)" = "lab-ubu-01"
check "R4  192.168.56.10/24 is configured"         bash -c "ip -4 -br a | grep -q '192.168.56.10/24'"
check "R4  the address comes from netplan"         sudo grep -rqs '192.168.56.10' /etc/netplan/
check "R4  exactly one default route"              bash -c "[ \$(ip route | grep -c '^default') -eq 1 ]"
check "R4  internet reachable by name"             ping -c 1 -W 3 ubuntu.com
check "R7  lab-win-01 answers ping"                ping -c 1 -W 2 192.168.56.20

echo "== SSH =="
check "R5  password login is off"                  bash -c "sudo sshd -T | grep -qx 'passwordauthentication no'"
check "R5  root login is off"                      bash -c "sudo sshd -T | grep -qx 'permitrootlogin no'"
check "R5  I have an authorized key"               test -s "$HOME/.ssh/authorized_keys"

echo "== Files =="
for d in docs scripts logs backups; do
    check "R6  ~/lab/$d exists"                    test -d "$HOME/lab/$d"
done
check "R6  cheat sheet exists"                     test -s "$HOME/lab/docs/cheatsheet.md"
check "R6  at least one alias in ~/.bashrc"        grep -q '^alias ' "$HOME/.bashrc"

echo "== Backup =="
check "R10 backup-lab.sh is executable"            test -x "$HOME/lab/scripts/backup-lab.sh"
check "R10 backup target reachable over SSH"       ssh -o BatchMode=yes -o ConnectTimeout=5 backup-target true
check "R10 a backup finished OK in the last 48 h"  bash -c "find '$HOME/lab/logs/backup.log' -mmin -2880 | grep -q . && tail -n 20 '$HOME/lab/logs/backup.log' | grep -q 'Backup finished OK'"
check "R10 backups exist on the target"            bash -c "ssh -o BatchMode=yes backup-target 'ls backups/lab-ubu-01/*.tar.gz' | grep -q ."
check "R11 backup plan exists"                     test -s "$HOME/lab/docs/backup-plan.md"

echo "== Security =="
check "R12 no updates pending"                     bash -c "[ \$(apt list --upgradable 2>/dev/null | grep -c upgradable) -eq 0 ]"
check "R12 no restart pending"                     test ! -e /var/run/reboot-required
check "R12 unattended-upgrades is enabled"         grep -q 'Unattended-Upgrade "1"' /etc/apt/apt.conf.d/20auto-upgrades
check "R13 ufw is active"                          bash -c "sudo ufw status | grep -q 'Status: active'"
check "R13 ufw denies incoming by default"         bash -c "sudo ufw status verbose | grep -q 'deny (incoming)'"
check "R13 ufw allows SSH"                         bash -c "sudo ufw status | grep -qE '^(OpenSSH|22/tcp)'"

echo
echo "Result: $pass passed, $fail failed"
[ "$fail" -eq 0 ]
```

"No updates pending" uses `apt list --upgradable`, which only knows what the last `apt update` found. Run `sudo apt update` first for an honest answer.

### The self-check script for `lab-win-01`

Save it as `C:\Users\Public\check-lab.ps1` on `lab-win-01`, and run it in **Terminal (Admin)**:

```powershell
# check-lab.ps1: checks lab-win-01 against the Level 0 capstone requirements.
# Read-only. Run in an elevated PowerShell: powershell -ExecutionPolicy Bypass -File C:\Users\Public\check-lab.ps1
$script:pass = 0; $script:fail = 0
function Check([string]$Desc, [scriptblock]$Test) {
    try { $ok = [bool](& $Test) } catch { $ok = $false }
    if ($ok) { "PASS  $Desc"; $script:pass++ } else { "FAIL  $Desc"; $script:fail++ }
}
$ts = 'HKLM:\System\CurrentControlSet\Control\Terminal Server'

"== Identity and network =="
Check "R1  computer name is LAB-WIN-01"        { $env:COMPUTERNAME -eq 'LAB-WIN-01' }
Check "R7  static IP 192.168.56.20"            { Get-NetIPAddress -IPAddress 192.168.56.20 -PrefixOrigin Manual -ErrorAction Stop }
Check "R7  Host-only network is Private"       { (Get-NetIPAddress -IPAddress 192.168.56.20 | Get-NetConnectionProfile).NetworkCategory -eq 'Private' }
Check "R7  ping (ICMPv4 echo) is allowed"      { Get-NetFirewallRule -DisplayName 'File and Printer Sharing (Echo Request - ICMPv4-In)' | Where-Object { $_.Enabled -eq 'True' } }
Check "R7  lab-ubu-01 answers ping"            { Test-Connection 192.168.56.10 -Count 1 -Quiet }

"== Accounts and Remote Desktop =="
Check "R8  labuser exists and is enabled"      { (Get-LocalUser labuser -ErrorAction Stop).Enabled }
Check "R8  labuser is NOT an administrator"    { -not (Get-LocalGroupMember Administrators | Where-Object Name -like '*\labuser') }
Check "R8  labuser is a Remote Desktop User"   { Get-LocalGroupMember 'Remote Desktop Users' | Where-Object Name -like '*\labuser' }
Check "R8  labadmin is an administrator"       { Get-LocalGroupMember Administrators | Where-Object Name -like '*\labadmin' }
Check "R8  Remote Desktop is on"               { (Get-ItemProperty $ts).fDenyTSConnections -eq 0 }
Check "R8  Network Level Authentication is on" { (Get-ItemProperty "$ts\WinStations\RDP-Tcp").UserAuthentication -eq 1 }

"== Security =="
$mp = Get-MpComputerStatus
Check "R14 Defender real-time protection on"   { $mp.RealTimeProtectionEnabled }
Check "R14 Defender tamper protection on"      { $mp.IsTamperProtected }
Check "R14 signatures updated in last 3 days"  { $mp.AntivirusSignatureLastUpdated -gt (Get-Date).AddDays(-3) }
Check "R14 firewall on in every profile"       { -not (Get-NetFirewallProfile | Where-Object { $_.Enabled -ne 'True' }) }
Check "R12 no restart pending for updates"     { -not (Test-Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired') }
Check "R12 an update installed in last 35 days" { (Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 1).InstalledOn -gt (Get-Date).AddDays(-35) }

""
"Result: $($script:pass) passed, $($script:fail) failed"
```

`-ExecutionPolicy Bypass` runs this one file without changing the computer's policy. Execution policies and signed scripts are covered in 1A2.

### Writing a rebuild runbook

A **runbook** is a recipe someone else could follow at 3 a.m. Yours rebuilds `lab-ubu-01` from nothing. Structure it like this, in `docs/runbook-rebuild-lab-ubu.md`:

```markdown
# Runbook: rebuild the lab Ubuntu server

**Last tested:** <date>   **Time to rebuild:** <measured>   **Time to restore data:** <measured>

## You need
- Ubuntu Server ISO (version), VirtualBox, the KeePassXC lab database
- Access to lab-ubd-01 (backup target) and your personal SSH key

## 1. Create the VM
<!-- Name, OS type, CPU, RAM, disk, adapters: exact values. -->

## 2. Install Ubuntu
<!-- Installer choices that matter: hostname, user, OpenSSH server. -->

## 3. Network
<!-- The netplan file, in full. How to apply and check it. -->

## 4. SSH
<!-- Copy key, the sshd_config.d file in full, how to test before closing the session. -->

## 5. Updates and firewall
<!-- Commands. -->

## 6. Restore data from backup
<!-- Which archive, how to fetch, verify, extract, compare. -->

## 7. Backup job
<!-- Backup key, ~/.ssh/config, the script, a first test run. -->

## 8. Check
<!-- Run check-lab.sh. Expected result. -->

## Known pitfalls
<!-- What went wrong when you tested this runbook, and how to avoid it. -->
```

Write it **before** Task 3 from your notes and the lesson files, then **follow it literally** in Task 3 and fix every step that was wrong or missing. A runbook nobody has tested is as unreliable as an untested backup.

### Checking a repository for secrets

Before a repository is shared with anyone, search it. On your host, download the repository as a ZIP (**Code → Download ZIP**), unpack it, and search:

```bash
cd ~/Downloads/homelab-main
grep -rniE 'password|passwd|secret|token|api[_-]?key|BEGIN .*PRIVATE KEY' .
grep -rnoE '([0-9]{1,3}\.){3}[0-9]{1,3}' . | grep -vE '192\.168\.56\.|10\.0\.2\.|127\.0\.0\.1|0\.0\.0\.0'
```

The first search finds words that often come with secrets. The second lists every IPv4 address that isn't a lab, NAT or loopback address: check each one, because it could be your home or public IP. Also look for: real names, email addresses, phone numbers, employer names, screenshots that show any of these, and the **commit history** (**Insights → Commits** shows every old version). If a secret was ever committed, treat it as leaked: change it, even after you delete the file.

On Windows, the first search looks like this: `Get-ChildItem -Recurse -File | Select-String -Pattern 'password|passwd|secret|token|api[_-]?key|PRIVATE KEY'`. Or copy the folder to `lab-ubd-01` and use the commands above.

### Presenting your lab in two minutes

Interviewers often say: "Tell me about your home lab." You have two minutes before their attention drifts. A structure that works:

| Part | Time | Content |
|---|---|---|
| **What it is** | 20 s | "A VirtualBox lab with an Ubuntu server, an Ubuntu workstation and a Windows 11 machine, on an isolated network, managed like a small company." |
| **What I built** | 40 s | Three or four concrete things, with one detail each: key-only SSH with a firewall, a backup script with verification and retention, RDP for a standard user, documentation and tickets in GitHub |
| **A problem I solved** | 40 s | One real story, with the cause and how you found it. Your best break-fix ticket |
| **What I learned / what's next** | 20 s | One honest lesson, and what you're building next (Level 1: a domain, a router, monitoring) |

Then **stop talking** and let them ask. Have the README or diagram ready to share on screen.

---

## Practice

### Task 1: The audit

1. Copy both self-check scripts to their machines and run them ([Linux](#the-self-check-script-for-lab-ubu-01), [Windows](#the-self-check-script-for-lab-win-01)). Save the full output.
2. Go through the [requirements table](#the-requirements) row by row. For each row, write **PASS**, **FAIL** or **PARTLY**, and how you proved it. Rows the scripts can't check (R2, R3, R9, R11, R15, R16) you check by hand.
3. Put the result in your repository as `docs/capstone-audit.md`.

### Task 2: Close the gaps

1. For **every** FAIL or PARTLY, open a ticket in `homelab` (type, priority, machine), as in 0O1.
2. Fix each one, with work notes and a resolution, and close the ticket.
3. Run both scripts again until everything passes. Save the final output in `docs/capstone-audit.md` under the first one: the before and after is part of your portfolio.

### Task 3: Disaster day: rebuild from your documentation

Imagine `lab-ubu-01`'s disk has died. Can you bring it back with only your documentation and your backup?

1. Write the **rebuild runbook** ([guide](#writing-a-rebuild-runbook)) from your notes.
2. Open a `type: change` ticket: *Test rebuild of the lab server as lab-ubu-02*.
3. **Start a timer.** Follow your runbook **literally** to build a new VM, **`lab-ubu-02`**, with the Host-only IP **`192.168.56.12`**. (Using a new name and IP means `lab-ubu-01` keeps running and nothing conflicts.)
4. Restore `~/lab` from the **newest backup** on `lab-ubd-01`. Verify the checksum and compare the restored files with the originals on `lab-ubu-01` (`diff -r` over `scp`, or compare `sha256sum` lists).
5. **Stop the timer** when `lab-ubu-02` has its data, key-only SSH, a firewall and updates. Write down the time, split into *rebuild* and *restore*.
6. Every time the runbook was wrong, unclear or missing a step, note it, and fix the runbook afterwards. Add a *Known pitfalls* section.
7. Close the ticket with the times and the lessons learned. Update `backup-plan.md` with the real RTO.
8. Keep `lab-ubu-02` until the end of the capstone if you have the disk space, then delete it (**Remove → Delete all files**) and remove its entry from the inventory, or keep it and document it. Your choice: just make the documentation match reality.

### Task 4: Break-fix challenge

Ask a friend to break **three** things in your lab while you're away, choosing from the list below, and to write down what they did (keep it sealed). Show them how to get to each machine; they can follow the hints. Take snapshots of all VMs first.

| # | What they break | How (for the friend) |
|---|---|---|
| 1 | `lab-ubu-01` loses internet | VirtualBox → Settings → Network → Adapter 1 → Advanced → untick *Cable connected* |
| 2 | Names don't resolve on `lab-ubu-01` | `sudo resolvectl dns enp0s3 192.0.2.53` (wrong DNS, lasts until restart) |
| 3 | SSH key login fails | On `lab-ubu-01`: `chmod 777 ~/.ssh` (SSH refuses keys when permissions are too open) |
| 4 | The backup fails | On `lab-ubd-01`: `chmod a-w ~/backups/lab-ubu-01` |
| 5 | `labuser` can't RDP | On `lab-win-01` (as admin): `net localgroup "Remote Desktop Users" labuser /delete` |
| 6 | `ping` to Windows fails | On `lab-win-01`: `Set-NetConnectionProfile -InterfaceAlias "Host-only" -NetworkCategory Public` |
| 7 | SSH is blocked | On the `lab-ubu-01` console in VirtualBox: `sudo ufw insert 1 deny OpenSSH` |
| 8 | The disk fills up | On `lab-ubu-01`: `fallocate -l 5G ~/lab/backups/huge.file` (adjust to leave the disk almost full) |

Then:

1. For each symptom you notice, open an **incident** ticket from the user's point of view ("backup failed last night"), **before** you start investigating.
2. Diagnose with the methods from the lessons: the network ladder (0N1), logs (0L2), the troubleshooting method (0O1). Write work notes with times.
3. Fix it, verify it, and write the resolution. Then compare with your friend's sealed note. Did you find the real cause, or only a symptom?
4. How long did each take? Which tool led you to the answer?

### Task 5: Documentation and repository review

1. Review the **README** against [R16](#the-requirements): every section present, every fact true **today** (IP addresses, VM list, what's in `docs/`). Update the date.
2. Add `scripts/` to the repository with `backup-lab.sh`, `check-lab.sh`, `check-lab.ps1` and your `sshd_config.d` and netplan files. (No private keys, no `~/.ssh/config` with real user names if you prefer.)
3. Run the [secrets check](#checking-a-repository-for-secrets) on a downloaded copy. Fix what it finds, and check the commit history.
4. Ask a friend to read the README for five minutes, then ask them: what is this lab, and what can its owner do? If they can't say, improve the first paragraph.
5. **Decide** whether to make the repository **public** as your portfolio (**Settings → General → Danger Zone → Change visibility**). It's your choice. If you do, re-read everything once more, as a stranger and as an employer would. If you don't, you can still show it on screen in interviews.

### Task 6: Present your lab

1. Write a **one-page lab summary** (`docs/lab-summary.md`): what the lab is, a small diagram, what you built (5–6 bullet points), your two best troubleshooting stories in three sentences each, and what's next. This is the page you'd send to an employer.
2. Prepare your **two-minute presentation** ([structure](#presenting-your-lab-in-two-minutes)). Don't write it word for word: write five keywords on a card.
3. **Record yourself** (phone camera is fine) giving it. Watch it: Was it under two minutes? Did you use jargon you couldn't explain? Did you mention a real problem and how you found it?
4. Give it to a friend, live. Ask them to ask you three questions afterwards, ideally using the interview tables from the lessons.
5. Add the line "Home lab: [link]" (or "available on request") to your CV.

### Task 7: Retrospective and readiness for Level 1

Write `docs/level-0-retrospective.md`:

1. **What went well**, and **what was hard**, in each lesson. Be specific.
2. **Your skills self-assessment**: for each track, rate yourself from 1 (heard of it) to 4 (can do it alone and explain it), and compare with the Trainee row of the [skills matrix](../README.md) in the course README.
3. **Your numbers**: tickets opened and closed, your rebuild and restore time, your break-fix times.
4. **Three things you'll do differently** in Level 1 (for example: "ticket first, then fix", "snapshot before every change").
5. Take a **`0X-done`** snapshot of every VM, and update the change log in your README.

### Done when

- [ ] Both self-check scripts pass completely, and the before/after output is in `docs/capstone-audit.md`
- [ ] Every requirement R1–R16 is PASS, each with its proof
- [ ] Every gap you found has a closed ticket
- [ ] You rebuilt the server as `lab-ubu-02` from your runbook, restored the data, compared it, and recorded the rebuild and restore times
- [ ] The runbook was corrected after the test and says when it was last tested
- [ ] Three break-fix incidents are diagnosed, fixed, documented and compared with what was actually broken
- [ ] The repository passed your secrets check, and its README is accurate today
- [ ] You've given your two-minute presentation live and answered three questions
- [ ] Your retrospective is written, and every VM has a `0X-done` snapshot

---

## Review questions: Level 0

These cover the whole level. If you can't answer one, go back to the lesson in brackets.

1. Why is a snapshot not a backup? What is it good for? (0C1, 0A1)
2. Which VirtualBox network modes does your lab use, and what does each give the VMs? (0C1)
3. Why did you turn off SSH password logins, and what must you check before restarting SSH? (0L1)
4. How do you find which files fill a disk? Which process uses the CPU? (0L2)
5. Why does daily work happen in a standard Windows account? How does a standard user get admin rights for one task? (0W1)
6. What's the difference between the Public and Private network profile on Windows, and why did it matter in your lab? (0W1)
7. A user has internet by IP but not by name. Which layer is failing, and what do you check? (0N1)
8. Why does a computer have only one default gateway? (0N1)
9. What does `set -euo pipefail` protect against? (0A1)
10. Explain 3-2-1. Which part does your lab not meet, and what would it take? (0A1)
11. Why are passkeys stronger than codes from an authenticator app? (0S1)
12. What must you do before enabling a firewall on a remote server? (0S1)
13. What's the difference between an incident and a problem? (0O1)
14. What makes a good escalation? (0O1)
15. Your rebuild runbook worked on the first try. What does that tell you, and what doesn't it tell you? (0X)

## Discussion question

You now have a working, documented lab and a set of real troubleshooting stories. An employer asks: "This is a home lab. How is that relevant to a company with 300 users?" What would you answer? Which skills transfer directly, which don't, and what would you need to learn first in a real company?

---

## Extra tasks for self-study

- **Run the self-check every week.** Add `check-lab.sh` to `cron` on `lab-ubu-01` with its output in `~/lab/logs/`. When something fails, it becomes a ticket. (Scheduling in detail: 1L2.)
- **Check the other machines from one place.** Extend `check-lab.sh` so it also checks `lab-ubd-01` over SSH (`ssh lab-ubd-01 'command'`): updates pending, reboot required, free disk space.
- **Off-site copy.** Your backups are on two VMs on the same host. Copy the newest backup to an external disk or a cloud drive you control (encrypted: `gpg -c archive.tar.gz`). That closes the "1 off-site" in 3-2-1. Document it.
- **A second rebuild.** Rebuild `lab-win-01`'s configuration on a fresh Windows VM from a runbook: accounts, RDP, network, firewall rule. Which steps could you script in PowerShell? Keep that script for 1A2.
- **A lab status page.** Add a "Status" section to the README with the date of the last self-check, the last backup, the last restore test and the last update. Keep it honest: it shows you maintain things, not just build them.
- **Mock interview.** Ask a friend to interview you for a helpdesk job for 20 minutes, using the interview tables from every Level 0 lesson. Record it, watch it, improve.

---

## Tips and Tricks (TaT)

### Keyboard shortcuts that save time

| Shortcut or command | What it does |
|---|---|
| VirtualBox: `Right Ctrl+T` | Take a snapshot of the running VM |
| VirtualBox: select several VMs with `Ctrl`, then **Start** | Start the whole lab at once |
| `bash check-lab.sh \| tee ~/lab/logs/check-$(date +%F).txt` | Run the check and keep its output |
| GitHub: `t` in a repository | Find a file by name |
| GitHub: `.` in a repository | Opens the repository in a web editor, for quick documentation fixes |

### Useful tricks

| Trick | What it does |
|---|---|
| `VBoxManage startvm lab-ubu-01 --type headless` | Starts a VM without a window: you only need SSH anyway |
| `VBoxManage list runningvms` | Which VMs are on right now |
| `VBoxManage snapshot lab-ubu-01 take "0X-done" --description "End of Level 0"` | Snapshots from the command line, easy to script for all VMs |
| A **"start lab" script** on your host | Starts all VMs headless in the right order: backup target first, then the server |
| Write the runbook in the order you'd **do** it, not the order you learned it | A rebuild starts with the network and SSH, not with the cheat sheet |
| Put the **last-tested date** at the top of every runbook and KB article | Readers know at once whether to trust it |
| Keep a "brag document": one line every time you solve something | When you update your CV or prepare for an interview, the stories are already written |

### Fun facts

- **"Disaster recovery" became a business discipline** after companies lost entire data centres to fires, floods and power failures in the 1970s and 1980s. Today, many companies run regular "game days" where they switch off systems on purpose to check that recovery works.
- **Netflix built a tool to break its own systems.** Its "Chaos Monkey" randomly shuts down production servers during working hours, so engineers must design everything to survive failures. Your break-fix challenge is the same idea, on a smaller scale.
- **Many admins started with a home lab.** It's one of the most common answers when experienced sysadmins are asked how they got their first job: a lab, built and broken many times, and the stories that came with it.
- **The word "runbook"** comes from the days of mainframes: operators followed printed books of instructions for running batch jobs, step by step. The idea survived; the paper didn't.

### Just for fun

- **Lab birthday.** Look up the creation date of your first VM (VirtualBox: its log files, or the date on its folder). How many days ago was it? How many snapshots, tickets and backups have you made since? Put the numbers in your retrospective.
- **Speed run.** After the capstone, try the rebuild again with your corrected runbook and beat your own time. Then think: which steps took longest, and which could a script do?
- **Lab logo.** Make an ASCII-art banner with `figlet` for `/etc/motd` on every Linux VM, showing the machine's name and role, so you always know where you are after logging in.
- **The museum.** Keep a screenshot of your very first, messy network diagram from 0C1 next to the final one. Seeing how far you've come is worth it.

### Tip: say it in an interview

Interviewers love candidates with a home lab, but only if they can talk about it. Use your lab as experience: say clearly that it's **your lab**, never pretend it was a production system, and talk about what went wrong and how you fixed it. Problems you solved are worth more than steps you followed.

Use this structure for every answer: **what the task was → what you did → what you learned or would do differently**. Below are typical questions for this capstone, with example answers. Rewrite them in your own words, with your own details: what really happened in *your* lab.

| They ask | You can say |
|---|---|
| "Tell me about your home lab." | Your [two-minute presentation](#presenting-your-lab-in-two-minutes). Then stop and let them ask. |
| "How do you know your systems are configured correctly?" | "I wrote requirements and two read-only check scripts, one in Bash and one in PowerShell, that test each one: static IPs, key-only SSH, firewall rules, Defender status, recent backups. Every failure became a ticket, and I keep the before and after results." |
| "Have you ever restored a system from scratch?" | "Yes, as a test. I wrote a rebuild runbook for my lab server, followed it literally to build a new VM, and restored the data from my backups. It took me [time], and the runbook had [number] mistakes that I fixed. Now it says when it was last tested." |
| "Tell me about a time you troubleshot something you didn't cause." | "A friend broke three things in my lab without telling me what. One was [symptom]: I opened a ticket first, then [steps], and found [cause]. The interesting part was [what misled you at first]." |
| "How is a home lab relevant to a company?" | "The scale is different, but the habits are the same: document everything, change things through tickets, test backups by restoring, check configuration against requirements, and keep users informed. What I still need to learn is working with a team, change approval, and managing hundreds of machines with central tools, which is what I'm working on next." |
| "What would you do differently?" | One honest point from your retrospective, for example: "I'd write the runbook while building, not afterwards. I had to rediscover several steps during the rebuild." |

> **Show, don't just tell.** Bring your lab summary to interviews, printed or on screen. A one-page summary with a diagram, the check results and one good troubleshooting story is the strongest thing a Trainee can show.

---

## Troubleshooting

### Self-check scripts

| Problem | Likely cause and fix |
|---|---|
| `check-lab.sh` asks for a password several times | `sudo -v` at the start caches it; if your `sudo` timeout is very short, just enter it again |
| "backup target reachable" fails, but `ssh backup-target` works by hand | `BatchMode=yes` forbids password and passphrase prompts. The script must work with the backup key alone: check `IdentityFile` in `~/.ssh/config` |
| "no updates pending" fails right after updating | Phased updates or held packages. Check `apt list --upgradable`; if only phased updates remain, note it in the audit |
| PowerShell: `running scripts is disabled on this system` | Use `powershell -ExecutionPolicy Bypass -File …` as shown, from an elevated terminal |
| PowerShell: "computer name" fails | The Windows computer name differs from the VM name. **Settings → System → About → Rename this PC**, then restart. Update the inventory |
| PowerShell: "Host-only network is Private" fails | The adapter's profile reset after a network change. Set it again ([0W1](0W1%20Windows%20Basics.md#network-profile-public-or-private)) |
| PowerShell: "an update installed in last 35 days" fails on a new VM | `Get-HotFix` lists only some update types. Check **Settings → Windows Update → Update history** by hand and note it |

### Rebuild and restore

| Problem | Likely cause and fix |
|---|---|
| `lab-ubu-02` can't reach `lab-ubd-01` for the restore | The backup key and `~/.ssh/config` don't exist on the new VM yet: that's the disaster. Fetch the archive with your personal key, or from `lab-ubd-01` push it to `lab-ubu-02`. Add this to *Known pitfalls* |
| The restored files belong to the wrong user | Different user name or UID on the new VM. Use the same user name as on `lab-ubu-01`, or `sudo chown -R youruser: ~/lab` |
| IP conflict with `lab-ubu-01` | You used `.10` on the new VM. Use `.12` as planned |
| Not enough disk space for another VM | Use a smaller disk (15 GB is enough), or delete old snapshots you no longer need (keep at least one per VM) |

### Break-fix and repository

| Problem | Likely cause and fix |
|---|---|
| You can't find one of the three problems | Take a break, then go back to the method: what exactly is the symptom, what changed, which layer? If still stuck after your time box, open the sealed note for that one only, fix it, and write down what would have led you there |
| A fix didn't survive a restart | Some breakages were temporary (`resolvectl`), and some fixes were too. Check after a restart, and make permanent fixes in config files |
| The secrets check finds your real name or home IP in an old commit | Deleting the file doesn't remove it from history. For a private repository you'll keep private, note it. Before making it public, the simplest safe option is a **new** repository with the cleaned files only |

---

## Answer key (for mentors)

### Rubric

Score each area from 0 to 3. A strong Trainee capstone scores 2 or more everywhere and at least 24 in total.

| Area | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Requirements (R1–R16)** | Several missing | Most pass, gaps not documented | All pass, with proof | All pass, with proof and extra checks added |
| **Self-check scripts** | Not run | Run once, failures ignored | All pass, before/after kept | Extended (other machines, scheduled) |
| **Rebuild and restore** | Not done | Done without a runbook | Runbook followed, times recorded, runbook corrected | Repeated faster, steps scripted |
| **Break-fix** | Not done | Fixed with the sealed note | Found 2–3 causes with documented method | All found, root causes explained, prevention proposed |
| **Tickets** | None | Vague, no work notes | Clear titles, work notes, resolutions | Linked tickets, problems and changes used properly |
| **Documentation** | Missing or wrong | Exists but outdated | Accurate README, diagram, inventory, runbook, backup plan | Tested by someone else, dated, consistent everywhere |
| **Security of the repository** | Secrets found | Checked, some issues left | Clean, history checked | Clean, with a documented check procedure |
| **Presentation** | Not done | Over 4 minutes or unclear | 2 minutes, clear, one real story | Handles follow-up questions confidently |
| **Retrospective** | Not done | Generic | Specific, with numbers | Specific, with a realistic Level 1 plan |

### Review questions

1. A snapshot depends on the VM's own disk files and lives with them; losing the disk loses both. It's for quick undo before changes.
2. NAT (adapter 1): internet access through the host, each VM behind its own NAT. Host-only (adapter 2): a private network between host and VMs, for SSH, RDP and VM-to-VM traffic.
3. Passwords can be guessed and phished; keys can't. Test the config (`sshd -T` / `sshd -t`) and keep a second session open before restarting.
4. `df -h` then `du -h --max-depth=1 … | sort -h`, level by level. `htop` or `top` sorted by CPU, or `ps aux --sort=-%cpu`.
5. Malware and mistakes run with the account's rights. A UAC credential prompt with an admin account's credentials, for that one task.
6. Public is the strictest profile and blocks more (including ping by default rules); Private is for trusted networks. The Host-only network was detected as Public, so ping failed until it was set to Private and the ICMP rule enabled.
7. DNS (application layer). Check which DNS server is configured, test it with `nslookup name server`, try a known good server.
8. The default route is "everything else": two of them make the path unpredictable, and traffic may go to a network with no way out.
9. Continuing after errors, using unset variables (typos), and hiding failures in the middle of pipes.
10. Three copies, two types of storage, one off-site. The lab has no off-site (and no offline) copy; an encrypted copy on an external disk or cloud storage would add it.
11. They're bound to the real website's domain and can't be typed into a fake page; codes can be phished and replayed.
12. Allow the management connection (SSH) first, keep a second session open, and test with a new connection.
13. An incident is a disruption to restore quickly; a problem is the underlying cause to eliminate.
14. A clear summary, impact and priority, environment, exact errors, everything already checked with results, current theory, and what the user has been told.
15. That the documented steps produce a working server today. Not that it will work next year (software changes), for someone else (hidden assumptions), or under real pressure. Hence "last tested" dates and repeat tests.

**Discussion:** directly transferable: troubleshooting method, Linux and Windows administration basics, networking fundamentals, scripting, backups and restore testing, security habits, documentation, ticket discipline. Not transferable from a lab: scale (hundreds of machines need central management: domains, Group Policy, Intune, configuration management), teamwork and change approval, real users and their pressure, business priorities, compliance, budgets. A good answer is honest about the gap and shows a plan: exactly what Level 1 covers.
