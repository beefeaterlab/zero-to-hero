# T1 · KeePassXC: Your Password Database

> 🚧 **Work in progress.** This guide is a draft under review. Content and steps may still change.

| | |
|---|---|
| **Type** | Toolkit guide · [all Toolkit guides](README.md) |
| **When** | Before [0C1](../0%20-%20Trainee/0C1%20Virtualize%20Everything.md) (its Task 5 asks for a lab password database). [0S1](../0%20-%20Trainee/0S1%20Staying%20Safe.md) builds on it |
| **Time** | 30–45 minutes |
| **You will need** | Your computer. Optional: a USB stick for a backup copy |

## Why this tool

Your lab will soon have a dozen accounts: VM users, admin accounts, Windows passwords, router logins, later cloud accounts and service passwords. Every one should be **unique and long**. Nobody can remember that, so admins use a **password manager**.

**KeePassXC** is free, open source, and works on Windows, macOS and Linux. It keeps everything in **one encrypted file** (`.kdbx`) on your computer: no account, no cloud, no subscription. Many companies use the same KeePass file format for team passwords.

*Why* password managers matter, and how to judge password strength and 2FA, is in [0S1](../0%20-%20Trainee/0S1%20Staying%20Safe.md). This guide is the *how*.

### What you will have at the end

- KeePassXC installed, locking itself automatically, clearing copied passwords.
- A **lab database** `homelab.kdbx` with a strong master password, organised into groups, with your first entries.
- The habit of **generating** every lab password, never inventing one.
- A **backup** of the database file that you've tested.
- (Optional) logins filled in by the browser add-on or by Auto-Type.

---

## Step 1: Install

Download only from the official site: [keepassxc.org/download](https://keepassxc.org/download/).

| Host | How |
|---|---|
| **Windows** | The MSI installer from the download page, or `winget install KeePassXCTeam.KeePassXC` |
| **macOS** | The DMG from the download page (choose Apple silicon or Intel), or `brew install --cask keepassxc` |
| **Ubuntu / Debian** | `sudo apt install keepassxc`. The download page also lists the Flatpak and AppImage, which are usually newer |

## Step 2: Settings worth changing first

**Tools → Settings** (on macOS: **KeePassXC → Preferences**):

| Where | Setting | Why |
|---|---|---|
| **Security** | **Lock databases after inactivity of** 300 seconds | A forgotten open database is an open safe |
| **Security** | **Clear clipboard after** 10 seconds (the default; keep it) | Copied passwords don't stay in the clipboard |
| **Security** | **Lock databases when session is locked or lid is closed** | Locking your computer locks the database too |
| **General → File Management** | **Backup database file before saving** | A copy of the previous version, in case a save goes wrong |
| **General → File Management** | **Automatically save after every change** | You never lose a new entry |

## Step 3: Create the lab database

**Database → New Database**:

1. **Name:** `Home lab`. Description: "Passwords for the Zero to Hero lab".
2. **Encryption settings:** keep the defaults. KeePassXC picks a strong algorithm and makes unlocking take about a second, which makes guessing the master password very slow.
3. **Master password:** a **passphrase** of five or more random words. Click the dice icon to let KeePassXC generate one (**Passphrase** tab). Write it on paper the first week, until you know it by heart, and keep the paper somewhere safe at home.
4. Save the file as **`homelab.kdbx`** in your documents folder (not inside a VM folder, which you may delete one day).

> **Your master password can't be reset or recovered.** There's no "forgot password" link: if you lose it, the database is gone. That's the price of nobody else being able to open it.

**A key file** (optional): **Database → Database Security → Add additional protection → Add Key File**. Then you need the password **and** the file to open the database. It's stronger, but you must back up the key file separately from the database. For the lab, a strong passphrase alone is fine.

**Lab and personal: two databases.** Keep the lab in its own database, separate from your personal passwords. You'll show your lab, share screens and maybe give a mentor access, but never your bank login.

## Step 4: Organise it

Create **groups** (right-click the root group → **New Group**):

```
Home lab
├── Host            ← your own computer's lab-related accounts (if any)
├── Linux VMs       ← lab-ubu-01, lab-ubd-01, …
├── Windows VMs     ← lab-win-01: labuser, labadmin (0W1)
├── Network         ← routers, Wi-Fi, later OpenWRT and lab firewalls
├── Services        ← accounts for services you install later
├── Online accounts ← GitHub and others used for the course
└── Recovery codes  ← 2FA recovery codes (see 0S1)
```

## Step 5: Add your first entries

**Entries → New Entry** (`Ctrl+N`):

| Field | Example | Tip |
|---|---|---|
| **Title** | `lab-ubu-01 · SSH` | VM name, then what the login is for |
| **Username** | your lab user name | |
| **Password** | *generated* (dice icon) | **Always generate.** 20+ characters for anything you don't type by hand |
| **URL** | `ssh://192.168.56.10` | For web interfaces: the real address, so the browser add-on can match it |
| **Notes** | IP, ports, OS version, the snapshot names, where it's documented | Everything useful, except other secrets |
| **Tags** | `linux`, `lab` | Search by tag later |

**Passwords you'll type by hand** (in a VM console, before copy and paste works): use a **passphrase** from the generator, 4–5 words. Long and still typeable.

**Search:** `Ctrl+F`, or just start typing. Try `tag:linux` or `url:192.168.56`.

## Step 6: Use it every day

| Action | Shortcut |
|---|---|
| Copy the user name | `Ctrl+B` |
| Copy the password (cleared after 10 seconds) | `Ctrl+C` |
| Open the entry's URL | `Ctrl+Shift+U` |
| Auto-Type: type user name and password into the last window | `Ctrl+Shift+V` |
| Lock the database | `Ctrl+L` |
| Password generator | `Ctrl+G` (Tools menu) |

**Auto-Type** types the login for you into any window: a VM window, an RDP login, a program. Put the cursor in the user name field of the target window, then go to KeePassXC and press `Ctrl+Shift+V` on the entry. By default it types: user name, `Tab`, password, `Enter`. Note that it types like a keyboard, so the target window must accept keyboard input, and it needs special setup on some Linux desktops (Wayland).

**Browser add-on (optional):** **Tools → Settings → Browser Integration → Enable browser integration**, tick your browser, then install **KeePassXC-Browser** from your browser's official add-on store. Click the add-on's icon → **Connect**, and give the connection a name. Now login pages fill in from your database while it's unlocked. Useful for the web interfaces you'll meet later: Proxmox, routers, Zabbix.

## Step 7: Back it up, and test the backup

The whole database is **one file**. If your disk dies, it's gone, along with every lab password.

1. Copy `homelab.kdbx` (and the key file, if you use one, **to a different place**) to a USB stick or another disk.
2. **Test it:** open the copy on the stick with KeePassXC (**Database → Open Database**). If it opens with your master password, the backup works.
3. Repeat after big changes, or include the file in your backup plan from [0A1](../0%20-%20Trainee/0A1%20Your%20First%20Script%20and%20Your%20First%20Backup.md).

The file is encrypted, so you may also keep a copy in a cloud folder you already use. Its safety then depends entirely on your master password being strong.

> **Never** put the database in a public place, such as a GitHub repository, even a private one used for the course. Encrypted is good, but not published is better.

---

## Check that it works

- [ ] `homelab.kdbx` opens with your passphrase; the passphrase is not written anywhere digital.
- [ ] The database has the groups from Step 4 and at least one entry for each VM you have.
- [ ] Every lab password is generated.
- [ ] The database locks itself after 5 minutes without use.
- [ ] A backup copy opens on another drive.
- [ ] Your notes (T2) say *where* each password is stored, and contain no passwords.

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| **Database → Database Reports → Health Check** | Finds weak, reused and old passwords. You'll use it in 0S1 |
| **Entry → History** tab | Every previous version of the entry. Changed a password and the old one is still needed? It's here |
| Attachments (entry → **Advanced**) | Store a small file with the entry, such as a VPN profile or a license file. Encrypted like everything else |
| **Expires** date on an entry | KeePassXC marks it when it's time to change a password, such as for the Windows evaluation that expires |
| **SSH Agent** integration (**Settings → SSH Agent**) | KeePassXC can hold your SSH key and load it when the database is unlocked. An option for after 0L1 |
| **Database → Merge from Database** | Combine two copies that were changed separately |

### Fun facts

- **KeePassXC is a "fork of a fork".** The original KeePass appeared on Windows in 2003. KeePassX ported it to Linux and macOS, and KeePassXC ("Cross-platform Community edition") continued it in 2016 when KeePassX development slowed down.
- **The file format is an open standard in practice.** Dozens of apps on Android, iOS and other systems can open the same `.kdbx` file, so you're never locked into one program.
- **Making unlocking slow is a feature.** KeePassXC deliberately makes your computer work for about a second to check the master password. You wait a second once; an attacker trying billions of guesses waits a second for **each** one.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "How do you manage passwords for the systems you run?" | "In a password manager, never in documents or scripts. In my lab I use a KeePassXC database, separate from my personal one: every password generated and unique, organised by system, locked automatically, backed up and tested. My documentation only says where a credential is stored." |
| "A colleague asks you for the admin password by chat. What do you do?" | "I don't send passwords over chat or email. In a company, a shared vault with access per person or a proper secrets tool, so access can be removed later and is logged. In my lab I learned the habit of keeping secrets in one encrypted place only." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| **Wrong password** although you're sure | Caps Lock, keyboard layout (another language), or a key file is required. Click the eye icon to see what you're typing |
| Lost the master password | It can't be recovered. Create a new database and reset the lab passwords from inside the VMs (you can still log in through the VM console if you have an active session, or by resetting the password in recovery mode) |
| Auto-Type types into the wrong window or types nothing | Click into the target field first, then switch to KeePassXC. On Linux with Wayland, global Auto-Type is limited: use copy and paste or the browser add-on |
| The browser add-on doesn't fill anything | The database is locked, browser integration isn't enabled for that browser, or the entry's URL doesn't match the site |
| Saving fails, or "the file has been modified" | The file is open in two places, or a sync tool changed it. Use **Merge**, and keep only one copy open |
| The backup copy won't open | The copy was made while saving, or the key file is missing. Copy again with the database locked |

## Official documentation

- [KeePassXC download](https://keepassxc.org/download/) · [Getting Started guide](https://keepassxc.org/docs/KeePassXC_GettingStarted) · [User Guide](https://keepassxc.org/docs/KeePassXC_UserGuide)
- User Guide sections: [Creating your first database](https://keepassxc.org/docs/KeePassXC_UserGuide#_creating_your_first_database) · [Storing your database](https://keepassxc.org/docs/KeePassXC_UserGuide#_storing_your_database) · [Password generator](https://keepassxc.org/docs/KeePassXC_UserGuide#_password_generator) · [Database backup options](https://keepassxc.org/docs/KeePassXC_UserGuide#_database_backup_options) · [Auto-Type](https://keepassxc.org/docs/KeePassXC_UserGuide#_auto_type) · [Browser integration](https://keepassxc.org/docs/KeePassXC_UserGuide#_browser_integration) · [Keyboard shortcuts](https://keepassxc.org/docs/KeePassXC_UserGuide#_keyboard_shortcuts) · [SSH Agent integration](https://keepassxc.org/docs/KeePassXC_UserGuide#_ssh_agent_integration)
