# 0L1 · Linux Basics: SSH, Packages, Network, Editors

| | |
|---|---|
| **Level** | 0 · Trainee |
| **Tracks** | Linux (main) · Automation (nano & vim) · Security |
| **Target audience** | Beginners who have finished 0C1 and have a working lab |
| **Prerequisites** | [0C1 · Virtualize Everything](0C1%20Virtualize%20Everything.md): an Ubuntu Server VM and a Windows 11 VM, both with the NAT + Host-only network setup |
| **Time** | 8–10 hours (theory 3 h, practice 5–7 h) |
| **You will need** | One more VM: **Ubuntu Desktop** (2 vCPU, 4 GB RAM, 30 GB disk, NAT + Host-only), or a clone of your template |

## Lesson objective

Learn to manage a Linux server the way admins do every day: remotely, over SSH, from the command line.

By the end of this lesson you can:

- explain how SSH works and connect to a server with a password and with a key;
- generate SSH keys, protect them with a passphrase, and turn off password logins;
- install, update and remove software with `apt`;
- check a Linux server's network settings and give it a static IP address with netplan;
- edit configuration files in `nano` and survive in `vim`.

### What you will have at the end

| Result | Used in |
|---|---|
| Ubuntu Server `lab-ubu-01` with a **static IP** `192.168.56.10` on the Host-only network | Every Linux lesson: you always know where your server is |
| **Key-only SSH**: password and root logins off | 0A1 (backup script over SSH) and the Level 0 capstone |
| SSH keys with passphrases on Ubuntu Desktop and Windows (PuTTY and OpenSSH) | Every time you connect to a server |
| An Ubuntu Desktop VM `lab-ubd-01` as your Linux workstation | Client for SSH, `scp` and later lessons |
| An up-to-date server with `htop` and `curl` | Monitoring and troubleshooting tasks |
| A `lesson-2-done` snapshot | A safe point to return to |
| Updated network diagram and password database | Kept up to date for the whole course |

## Before you start

### You should already be able to

- Everything from [0C1](0C1%20Virtualize%20Everything.md): start and stop VMs, take and restore snapshots, log in to the Ubuntu Server console.
- Open a terminal on Linux and PowerShell on Windows.
- Type or paste a command exactly, and read its output for errors.

You **don't** need to know Linux commands yet: the [shell survival kit](#shell-survival-kit) below covers the minimum, and lesson 0L2 goes deeper.

### Quick self-check

- [ ] 0C1's "Done when" list is complete, and both VMs have a `clean-install` snapshot.
- [ ] I can SSH to `lab-ubu-01` with a password from my host (0C1, Task 2).
- [ ] I have about 30 GB free disk space for the Ubuntu Desktop VM.

## Your lab for this lesson

```
              Host-only network 192.168.56.0/24
   ┌──────────────────┬─────────────────────┬──────────────────┐
   │                  │                     │                  │
 Host            lab-ubu-01            lab-ubd-01          lab-win-01
 192.168.56.1    Ubuntu Server         Ubuntu Desktop      Windows 11
                 192.168.56.10         (DHCP)              (DHCP)
                 (static, Task 4)      SSH client          SSH client (PuTTY)
```

Each VM also has a NAT adapter for internet access. Use your own names from 0C1 if you chose a different naming scheme.

---

## Theory

Everything you need for this lesson is in this file. **Theory** explains how SSH, packages, networking and editors work. The **[Step-by-step guide](#step-by-step-guide)** after it shows how to do each job properly, with ready-made examples, and the **Practice** tasks refer to it. Official documentation is linked in every section for when you want more detail.

### Shell survival kit

You'll type every command in this lesson into a terminal. These basics save you hours of frustration:

| What | How |
|---|---|
| **`sudo`** | Runs one command as the administrator (`root`). It asks for **your** password. Nothing appears on screen while you type it, not even `*`. That's normal: type it and press `Enter` |
| **The prompt** | `youruser@lab-ubu-01:~$` tells you who you are, which machine you're on, and where you are. Check it before every command: are you on the client or the server? `$` is a normal user, `#` is `root` |
| **`~`** | Your home folder, for example `/home/youruser`. `~/.ssh` is the `.ssh` folder in it. Names starting with `.` are hidden: see them with `ls -a` |
| **Paths** | `/etc/ssh/sshd_config` is an **absolute** path (starts at `/`). `.ssh/config` is **relative** to where you are now (`pwd` shows it) |
| **Tab** | Completes commands and file names. Press it twice to see the options. It also prevents typos |
| **↑ / ↓** | Previous commands. `history` shows them all |
| **`Ctrl+C`** | Stops the running command. If the terminal seems stuck, try this first |
| **Copy and paste** | Linux terminal: `Ctrl+Shift+C` / `Ctrl+Shift+V` (`Ctrl+C` alone stops a command!). PuTTY: select text to copy, **right-click** to paste. PowerShell: `Ctrl+C` / `Ctrl+V` or right-click |
| **Help** | `command --help` for a short summary, `man command` for the manual (`q` to quit) |
| **Lines starting with `#`** | Comments in this lesson's code blocks. Don't type them |

### SSH

**Official documentation:**

- [Ubuntu Server docs: OpenSSH server](https://documentation.ubuntu.com/server/how-to/security/openssh-server): installing and configuring the SSH server on Ubuntu.
- OpenSSH manual pages: [`ssh`](https://man.openbsd.org/ssh) (the client), [`ssh-keygen`](https://man.openbsd.org/ssh-keygen) (keys), [`sshd_config`](https://man.openbsd.org/sshd_config) (every server option). The same pages are on your server: `man ssh`, `man ssh-keygen`, `man sshd_config`.
- [Microsoft: OpenSSH for Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh-overview): the SSH client built into Windows, used in Task 5.

**SSH (Secure Shell)** gives you an encrypted remote terminal on another machine. The server runs `sshd` and listens on **TCP port 22**. The client (`ssh`, PuTTY) connects to it.

| Term | Meaning |
|---|---|
| **Host key** | The server's own key pair. It proves you are talking to the right server. The fingerprint is saved in `~/.ssh/known_hosts` on your first connection |
| **Key pair** | Your private key (secret, stays on your computer) and public key (safe to share, goes to the server) |
| **`authorized_keys`** | `~/.ssh/authorized_keys` on the server: the list of public keys allowed to log in as that user |
| **Passphrase** | A password that encrypts your private key file. If someone steals the file, they still can't use it |
| **ssh-agent** | Keeps your unlocked key in memory, so you type the passphrase once per session, not on every connection |
| **Ed25519 / RSA** | Key algorithms. **Ed25519** is the modern default: short, fast, secure. RSA (3072+ bits) is older but still everywhere |

#### How an SSH connection works

When you type `ssh youruser@192.168.56.10`, this happens in about a second:

1. **TCP connection.** The client connects to port 22 on the server.
2. **Version exchange.** Both sides say which SSH version and software they run, for example `SSH-2.0-OpenSSH_9.6`.
3. **Key exchange.** Client and server agree on algorithms and create a shared secret key without ever sending it over the network. From now on everything, including your password, is encrypted.
4. **Server authentication.** The server proves its identity with its **host key**. The client compares it with `~/.ssh/known_hosts`. Unknown key: you're asked to confirm the fingerprint. Changed key: you get a loud warning and the connection stops.
5. **User authentication.** You prove who you are. With a **password**, it's sent through the encrypted tunnel. With a **key**, the server sends a challenge, your client signs it with the **private key**, and the server checks the signature with the **public key** from `authorized_keys`. The private key never leaves your computer.
6. **Session.** The server starts your shell. The same connection can also carry file transfers (`scp`, `sftp`) and forwarded ports.

`ssh -v` prints all these steps. Use it whenever a connection fails: the last lines show where it stopped.

#### SSH clients

| Client | Where | Key format | Notes |
|---|---|---|---|
| **OpenSSH** (`ssh`, `scp`, `sftp`) | Linux, macOS, Windows 10/11 and Server 2019+ | OpenSSH (`id_ed25519`, `id_ed25519.pub`) | The standard. Same commands everywhere |
| **PuTTY** (with PuTTYgen, Pageant, PSCP) | Windows (also Linux) | PuTTY's own `.ppk` | A GUI with saved sessions. PuTTYgen converts between `.ppk` and OpenSSH keys |
| **WinSCP** | Windows | `.ppk` or OpenSSH | A file manager over SFTP/SCP. Can reuse PuTTY sessions |

Why keys are better than passwords: a password can be guessed or brute-forced, and it travels to the server on every login. With a key, the private key never leaves your computer. Every server exposed to the internet gets thousands of password-guessing attempts per day.

### Package management in Debian-based systems

**Official documentation:** [Ubuntu Server docs: Install and manage packages](https://documentation.ubuntu.com/server/how-to/software/package-management). On the server: `man apt`.

Software in Ubuntu and Debian comes as `.deb` **packages** from **repositories**. `apt` downloads packages and their **dependencies**, and keeps everything up to date.

| Command | What it does |
|---|---|
| `sudo apt update` | Downloads the latest package lists from the repositories. Installs nothing |
| `sudo apt upgrade` | Upgrades installed packages. `full-upgrade` can also remove packages to complete an upgrade |
| `sudo apt install htop` | Installs a package and its dependencies |
| `sudo apt remove htop` | Removes a package, keeps its config files. `purge` removes the configs too |
| `sudo apt autoremove` | Removes dependencies nobody needs any more |
| `apt search nginx` / `apt show nginx` | Finds a package / shows its details |
| `apt list --installed` | Lists installed packages |
| `dpkg -L openssh-server` | Lists the files a package installed |

Repositories are configured in `/etc/apt/sources.list.d/` (Ubuntu 24.04 and newer use `ubuntu.sources`). Only add third-party repositories you trust: a package runs as root when it's installed.

Ubuntu's own repositories are split in two ways:

| Components (who supports it) | |
|---|---|
| **main** | Free software supported by Canonical |
| **restricted** | Proprietary drivers supported by Canonical |
| **universe** | Free software maintained by the community. Most packages live here |
| **multiverse** | Software with license restrictions |

| Pockets (which updates) | |
|---|---|
| `noble` | The packages as they were on release day |
| `noble-security` | Security fixes. Installed automatically every day on Ubuntu Server (`unattended-upgrades`) |
| `noble-updates` | Bug fixes |
| `noble-backports` | Newer versions of some programs. Used only when you ask for them |

**`apt` or `apt-get`?** Both use the same system. `apt` is for people: progress bars, colours, shorter commands. `apt-get` and `apt-cache` never change their output, so scripts use them. You'll also meet **snaps** (`snap list`): self-contained packages from Canonical's Snap Store, used for some desktop apps. On servers, `apt` is the main tool.

### Network configuration

**Official documentation:** [Ubuntu Server docs: Configuring networks](https://ubuntu.com/server/docs/explanation/networking/configuring-networks/) and [netplan.io](https://netplan.io/) (reference and ready-made examples).

| Command | Shows |
|---|---|
| `ip a` | Interfaces and their IP addresses |
| `ip r` | Routing table and the default gateway |
| `resolvectl status` | DNS servers in use |
| `ping`, `tracepath` | Whether a host is reachable, and the route to it |
| `ss -tlnp` | Which ports are open and which program listens on them |

**Ubuntu Server** configures the network with **netplan**: YAML files in `/etc/netplan/`. **Ubuntu Desktop** uses NetworkManager (the GUI or `nmcli`). In VirtualBox, the first adapter is usually `enp0s3` (NAT) and the second `enp0s8` (Host-only).

#### Why interfaces have such strange names

Modern Linux names network cards by **where they are**, so the names don't change after a reboot or when you add a card. `enp0s3` means **en** = Ethernet, **p0** = PCI bus 0, **s3** = slot 3. Wi-Fi cards start with `wl` (`wlp2s0`), and `lo` is the **loopback** interface, `127.0.0.1`, the machine talking to itself.

#### How the pieces fit together

```
 /etc/netplan/*.yaml  ──netplan──▶  systemd-networkd (Server)   ──▶  the interfaces
   (what you write)    generates    or NetworkManager (Desktop)        (what `ip a` shows)
```

You write the **desired state** in YAML. netplan translates it for the program that really manages the network: `systemd-networkd` on servers, NetworkManager on desktops. That's why you edit netplan files, not the network itself: changes made with `ip addr add` vanish at the next reboot.

**DNS** on Ubuntu goes through `systemd-resolved`. `/etc/resolv.conf` points to `127.0.0.53`, a local stub that forwards queries to the real DNS servers. `resolvectl status` shows which ones.

| | DHCP | Static |
|---|---|---|
| Who chooses the address | A DHCP server (your router, VirtualBox) | You |
| Good for | Laptops, desktops, test VMs | Servers, routers, printers: anything others need to find |
| Risk | The address can change | Two machines with the same address if you're careless. Keep a list (your network diagram) |

### Text editors

**Official documentation:** both editors come with their own: run **`vimtutor`** on your server (a 30-minute interactive vim course, built in) and press **`Ctrl+G`** inside `nano` for its help screen. More: [vim documentation](https://www.vim.org/docs.php), `man nano`.

On a server there is no Notepad. Learn at least one console editor well, and the bare minimum of `vim`, because sometimes it's the only editor there is.

| | nano | vim |
|---|---|---|
| Open | `nano file` | `vim file` |
| Start typing | Just type | `i` (insert mode) |
| Save | `Ctrl+O`, `Enter` | `Esc`, then `:w` |
| Exit | `Ctrl+X` | `Esc`, then `:q` |
| Save and exit | `Ctrl+O`, `Ctrl+X` | `Esc`, then `:wq` |
| Exit without saving | `Ctrl+X`, then `N` | `Esc`, then `:q!` |
| Search | `Ctrl+W` | `/text`, then `n` for next |

Editing a system file needs root: `sudo nano /etc/...`. Always make a copy first: `sudo cp file file.bak`.

**Why vim feels strange:** it has **modes**. In **Normal** mode (where you start), every key is a command: `dd` deletes a line, `u` undoes. In **Insert** mode, keys type text. **`Esc`** always takes you back to Normal mode. Once this clicks, vim stops being scary. The guide has a [vim survival sheet](#vim-survival-sheet).

---

## Step-by-step guide

Use this guide during the practice, and come back to it whenever you work with a Linux server. Commands are for Ubuntu 24.04 LTS; most work the same on any modern Debian or Ubuntu.

### Working with SSH keys

#### Generating a key

```bash
ssh-keygen -t ed25519 -C "youruser@lab-ubd-01"
```

| Prompt | What to answer |
|---|---|
| `Enter file in which to save the key` | Press **Enter** for the default `~/.ssh/id_ed25519`. Type another name only for a separate key, for example `~/.ssh/id_ed25519_work` |
| `Enter passphrase` | A long passphrase: several words are easier to remember than random characters. Store it in your password database |

The **comment** (`-C`) is just a label at the end of the public key. Use `user@machine`, so you know later which key belongs to which computer. Two files appear: `id_ed25519` (private) and `id_ed25519.pub` (public). To change the passphrase later: `ssh-keygen -p -f ~/.ssh/id_ed25519`.

Official reference: [`ssh-keygen`](https://man.openbsd.org/ssh-keygen).

#### Where the files live and which permissions they need

SSH refuses to use files that other users could read or change. If keys "suddenly stop working", check this table first:

| File | Where | Permissions | Command |
|---|---|---|---|
| `~/.ssh/` | Client and server | `700` (only you) | `chmod 700 ~/.ssh` |
| `id_ed25519` (private key) | Client | `600` | `chmod 600 ~/.ssh/id_ed25519` |
| `id_ed25519.pub` (public key) | Client | `644` | |
| `authorized_keys` | Server | `600` | `chmod 600 ~/.ssh/authorized_keys` |
| `known_hosts` | Client | `644` (or `600`) | |
| `config` | Client | `600` | `chmod 600 ~/.ssh/config` |

Your **home folder** on the server must not be writable by other users either.

#### Putting your public key on a server

| Situation | How |
|---|---|
| Linux or macOS client, password login still on | `ssh-copy-id youruser@192.168.56.10` ([reference](https://manpages.ubuntu.com/manpages/noble/man1/ssh-copy-id.1.html)) |
| Windows PowerShell, password login still on | `type $env:USERPROFILE\.ssh\id_ed25519.pub \| ssh youruser@192.168.56.10 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"` |
| Password login already off | Log in with a key that already works (or the VM console), open `~/.ssh/authorized_keys` in nano and paste the new public key **as one line** at the end |

Each line in `authorized_keys` is one key: `ssh-ed25519 AAAAC3Nza… youruser@lab-ubd-01`. To revoke a key, delete its line.

#### ssh-agent: type the passphrase once

| System | How |
|---|---|
| **Ubuntu Desktop** | An agent already runs in your desktop session. The first time you use the key, a window asks for the passphrase and can remember it until you log out. Check with `ssh-add -l` |
| **Linux server or plain terminal** | `eval "$(ssh-agent)"`, then `ssh-add`. The key stays unlocked until you close the terminal |
| **Windows (OpenSSH)** | In PowerShell **as admin**: `Get-Service ssh-agent \| Set-Service -StartupType Automatic; Start-Service ssh-agent`. Then, as yourself: `ssh-add`. The key stays available after reboots |
| **Windows (PuTTY)** | Start **Pageant**, right-click its tray icon → **Add Key**, choose the `.ppk` file |

`ssh-add -l` lists unlocked keys, `ssh-add -D` forgets them all. Official reference: [`ssh-agent`](https://man.openbsd.org/ssh-agent), [Microsoft: key-based authentication in OpenSSH for Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement).

#### PuTTY keys (.ppk) and OpenSSH keys

The same key pair can be used by both clients, but the private key file format differs. Convert with **PuTTYgen**:

- **OpenSSH → PuTTY:** **Conversions → Import key**, choose `id_ed25519`, enter the passphrase, then **Save private key** as `.ppk`.
- **PuTTY → OpenSSH:** **Load** the `.ppk`, then **Conversions → Export OpenSSH key**.
- **Public key for the server:** always copy it from the box *Public key for pasting into OpenSSH authorized_keys file*. The `.pub` file PuTTYgen saves is in a different format that `sshd` doesn't accept.

Official reference: [PuTTY documentation](https://www.chiark.greenend.org.uk/~sgtatham/putty/docs.html), [Using PuTTYgen](https://the.earth.li/~sgtatham/putty/latest/htmldoc/Chapter8.html).

#### The client config file: `~/.ssh/config`

Instead of remembering addresses, users and key files, write them down once:

```
# ~/.ssh/config
Host lab-ubu-01
    HostName 192.168.56.10
    User youruser
    IdentityFile ~/.ssh/id_ed25519

Host lab-*
    User youruser
    ServerAliveInterval 60
```

Now `ssh lab-ubu-01`, `scp file lab-ubu-01:/tmp/` and `rsync … lab-ubu-01:…` all work without extra options. SSH uses the **first** value it finds for each option, so put specific `Host` blocks before general ones (`Host lab-*`, `Host *`). On Windows the file is `%USERPROFILE%\.ssh\config`.

| Option | What it does |
|---|---|
| `HostName` | The real address or DNS name |
| `User` | The login name on the server |
| `Port` | Use when the server's SSH isn't on 22 |
| `IdentityFile` | Which private key to use |
| `ServerAliveInterval 60` | Sends a small packet every 60 s, so idle sessions aren't dropped by routers |
| `ProxyJump` | Connect through another server first (a "jump host"). You'll need it at Level 1 |

Official reference: [`ssh_config`](https://man.openbsd.org/ssh_config) ([ProxyJump](https://man.openbsd.org/ssh_config#ProxyJump), [IdentityFile](https://man.openbsd.org/ssh_config#IdentityFile)).

### Configuring the SSH server

#### How the server config is built

| File | Role |
|---|---|
| `/etc/ssh/sshd_config` | The main file from the package. **Don't edit it**: package updates may want to replace it |
| `/etc/ssh/sshd_config.d/*.conf` | Your own settings. Read in **alphabetical order**, and **the first value wins** |
| `/etc/ssh/ssh_host_*_key` | The server's host keys. Never copy them between servers |

That's why your file is called `10-lab.conf`: it is read before `50-cloud-init.conf`, which on some installations sets `PasswordAuthentication yes`.

#### The settings worth knowing

| Setting | Lab value | What it does |
|---|---|---|
| [`PasswordAuthentication`](https://man.openbsd.org/sshd_config#PasswordAuthentication) | `no` | Allows only keys. The single most effective setting |
| [`PermitRootLogin`](https://man.openbsd.org/sshd_config#PermitRootLogin) | `no` | Nobody logs in as root directly: people log in as themselves and use `sudo`. That's also how you see who did what |
| `PubkeyAuthentication` | `yes` (default) | Allows key logins |
| [`AllowUsers`](https://man.openbsd.org/sshd_config#AllowUsers) | `youruser` | Only these users may log in over SSH, even if others exist |
| [`MaxAuthTries`](https://man.openbsd.org/sshd_config#MaxAuthTries) | `3` | Wrong attempts per connection before it's closed |
| [`ClientAliveInterval`](https://man.openbsd.org/sshd_config#ClientAliveInterval) | `300` | The server checks every 5 minutes whether an idle client is still there |
| `X11Forwarding` | `no` | Graphical apps over SSH. Not needed on servers |
| `Port` | `22` | Changing it only reduces log noise (see the discussion question) |

#### The safe way to change SSH settings

Follow this order every time, on lab and real servers alike:

1. **Keep a working session open** (or have console access).
2. **Back up** if you edit an existing file: `sudo cp file file.bak`.
3. **Edit** your file in `/etc/ssh/sshd_config.d/`.
4. **Test the syntax:** `sudo sshd -t`. No output means no errors.
5. **Check the effective value:** `sudo sshd -T | grep -i passwordauthentication`. `-T` (capital) prints the configuration SSH will really use, after all files are combined.
6. **Restart:** `sudo systemctl restart ssh`. Existing sessions stay connected.
7. **Test from a new terminal** before you close the old one.

> **Changing the port on Ubuntu 22.10 and newer:** SSH is started by `ssh.socket`, which listens on the port. After changing `Port`, run `sudo systemctl daemon-reload && sudo systemctl restart ssh.socket`, otherwise SSH keeps listening on the old port.

Official reference: [`sshd_config`](https://man.openbsd.org/sshd_config), [`sshd`](https://manpages.ubuntu.com/manpages/noble/man8/sshd.8.html), [Ubuntu Server docs: OpenSSH server](https://documentation.ubuntu.com/server/how-to/security/openssh-server).

### Managing packages with apt

#### A safe update routine

```bash
sudo apt update                 # 1. refresh the package lists
apt list --upgradable           # 2. see what will change
sudo apt upgrade                # 3. install updates (read the summary, then answer Y)
sudo apt autoremove             # 4. remove leftovers
ls /var/run/reboot-required     # 5. if this file exists, a reboot is needed (usually a new kernel)
```

After an upgrade, `needrestart` checks which running services still use old libraries and restarts them. If it shows a purple screen asking which ones to restart, the defaults are fine: press **Enter**.

#### Finding and inspecting packages

| Question | Command |
|---|---|
| Which package has this program? | `apt search htop` (or just type the command: Ubuntu suggests the package if it's missing) |
| What is this package, how big is it? | `apt show htop` |
| Is it installed, which version, from which repository? | `apt policy htop` |
| Which files did it install? | `dpkg -L htop` |
| Which package owns this file? | `dpkg -S /usr/bin/htop` |
| What did I install and when? | `less /var/log/apt/history.log` |

#### Holding a package

Sometimes a program must stay on its current version, for example until you've tested the new one:

```bash
sudo apt-mark hold nginx        # apt upgrade will skip it
apt-mark showhold               # list held packages
sudo apt-mark unhold nginx
```

#### Repository files

`/etc/apt/sources.list.d/ubuntu.sources` in Ubuntu 24.04:

```
Types: deb
URIs: http://archive.ubuntu.com/ubuntu/
Suites: noble noble-updates noble-backports
Components: main restricted universe multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
```

**Suites** are the pockets and **Components** are the parts from the [Theory](#package-management-in-debian-based-systems). `Signed-By` is the key that proves the packages really come from Ubuntu. You'll add a third-party repository with its own key at Level 1.

#### Automatic security updates

Ubuntu Server installs security updates by itself every day with `unattended-upgrades`. Check that it's on and what it did:

```bash
systemctl status unattended-upgrades
less /var/log/unattended-upgrades/unattended-upgrades.log
```

Official reference: [`apt`](https://manpages.ubuntu.com/manpages/noble/man8/apt.8.html), [Ubuntu Server docs: Install and manage packages](https://documentation.ubuntu.com/server/how-to/software/package-management), [Automatic updates](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/).

### Configuring the network with netplan

#### Look before you change

```bash
ls /etc/netplan/               # existing files, usually 50-cloud-init.yaml
sudo netplan get               # the combined configuration from all files
sudo netplan status            # the current state of every interface
```

Files are read in **alphabetical order**, and for the same setting **the later file wins**. Your `60-hostonly.yaml` comes after `50-cloud-init.yaml`, so its settings take priority for `enp0s8`.

#### Example 1: DHCP (what the installer creates)

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

#### Example 2: static address without a gateway (Task 4, the Host-only adapter)

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      addresses: [192.168.56.10/24]
```

#### Example 3: a full static configuration (a real server in an office)

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.1.50/24]
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [192.168.1.1, 9.9.9.9]
        search: [lab.local]
```

| Key | Meaning |
|---|---|
| `addresses` | IP address **with** its prefix (`/24` = mask `255.255.255.0`) |
| `routes: - to: default, via:` | The default gateway. A server has **one** default gateway. Old guides use `gateway4:`, which is deprecated |
| `nameservers: addresses` | DNS servers |
| `nameservers: search` | Domains tried for short names: `ping fs01` tries `fs01.lab.local` |

#### Applying changes

| Command | What it does |
|---|---|
| `sudo netplan generate` | Only checks the files and generates the configuration. Nothing changes yet |
| `sudo netplan try` | Applies the change and **rolls it back after 120 seconds** unless you press **Enter**. Always use it over SSH |
| `sudo netplan apply` | Applies the change immediately, without a safety net |

> **The installer's file may come back.** On some installations `50-cloud-init.yaml` is rewritten by `cloud-init` at boot. That's why you add your own file instead of editing it. If you ever must edit it, first turn off cloud-init's network management: create `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg` with the line `network: {config: disabled}`.

Official reference: [netplan documentation](https://netplan.readthedocs.io/en/stable/), [YAML reference](https://netplan.readthedocs.io/en/stable/netplan-yaml/), [examples](https://netplan.readthedocs.io/en/stable/examples/).

#### The same on Ubuntu Desktop: NetworkManager

Ubuntu Desktop uses NetworkManager. In the GUI: **Settings → Network → ⚙ next to the adapter → IPv4 → Manual**. From the terminal:

```bash
nmcli connection show                       # connection names, e.g. "Wired connection 2"
sudo nmcli connection modify "Wired connection 2" ipv4.method manual ipv4.addresses 192.168.56.20/24
sudo nmcli connection up "Wired connection 2"
nmcli device status
```

Official reference: [`nmcli`](https://manpages.ubuntu.com/manpages/noble/man1/nmcli.1.html).

### Editing files

#### nano, beyond the basics

The bottom two lines of nano always show the main shortcuts: `^` means **Ctrl**, `M-` means **Alt**.

| Action | Keys |
|---|---|
| Cut the current line / paste it | `Ctrl+K` / `Ctrl+U` |
| Undo / redo | `Alt+U` / `Alt+E` |
| Search / next match | `Ctrl+W` / `Alt+W` |
| Search and replace | `Ctrl+\` |
| Go to line number | `Ctrl+_` (or `Alt+G`) |
| Show line numbers on/off | `Alt+N` |
| Open a file with line numbers | `nano -l file` |

Make the defaults better for config files: create `~/.nanorc` with

```
set linenumbers
set tabstospaces
set tabsize 2
```

`tabstospaces` turns `Tab` into spaces, which avoids the YAML errors from Task 4. Official reference: [`nano`](https://manpages.ubuntu.com/manpages/noble/man1/nano.1.html), [`nanorc`](https://manpages.ubuntu.com/manpages/noble/man5/nanorc.5.html).

#### vim survival sheet

All commands below are typed in **Normal** mode (press `Esc` first).

| Goal | Keys |
|---|---|
| Start typing before / after the cursor / on a new line | `i` / `a` / `o` |
| Move | arrow keys, or `h` `j` `k` `l` |
| Start / end of the line | `0` / `$` |
| First / last line of the file, or line 42 | `gg` / `G` / `42G` |
| Delete a character / a whole line | `x` / `dd` |
| Copy a line / paste it below | `yy` / `p` |
| Undo / redo | `u` / `Ctrl+R` |
| Search, next, previous | `/text`, `n`, `N` |
| Replace everywhere in the file | `:%s/old/new/g` |
| Show line numbers | `:set number` |
| Save / quit / both / quit without saving | `:w` / `:q` / `:wq` / `:q!` |
| Throw away all changes since the last save | `:e!` |

Built-in course: `vimtutor`. Official reference: [vim documentation](https://www.vim.org/docs.php), and `:help` inside vim.

#### Choosing your default editor

Some commands open an editor for you (`crontab -e`, `visudo`, `git commit`). Choose which one:

```bash
sudo update-alternatives --config editor     # system-wide default
export EDITOR=nano                           # for you; add the line to ~/.bashrc to keep it
```

**`sudoedit /etc/file`** (or `sudo -e`) is a safer way to edit system files: the editor runs as you, with your settings, and only saving the file uses root rights.

### Copying files over SSH

| Tool | Best for | Example |
|---|---|---|
| **`scp`** | One file or a few, quickly | `scp report.txt lab-ubu-01:/tmp/` |
| **`rsync`** | Folders, repeated copies, backups: copies only what changed | `rsync -av ~/lab-files/ lab-ubu-01:~/lab-files/` |
| **`sftp`** | Browsing and moving files interactively | `sftp lab-ubu-01`, then `ls`, `get`, `put`, `bye` |
| **WinSCP** | The same from Windows, with a GUI | Drag and drop |

All of them use your SSH keys, your `~/.ssh/config`, and port 22.

#### The rsync trailing slash

The most common rsync mistake. Watch the end of the **source** path:

| Command | Result on the server |
|---|---|
| `rsync -av ~/lab-files/ lab-ubu-01:~/backup/` | The **contents** of `lab-files` go into `backup/` |
| `rsync -av ~/lab-files lab-ubu-01:~/backup/` | The **folder** itself goes in: `backup/lab-files/` |

#### Options you'll use

| Option | Meaning |
|---|---|
| `-a` | Archive: folders recursively, keep permissions and times |
| `-v` | Show what's copied |
| `-z` | Compress during transfer (helps on slow links) |
| `-n` (`--dry-run`) | Show what **would** happen without copying anything. Use it before `--delete` |
| `--delete` | Delete files on the target that no longer exist in the source: a true mirror. Dangerous with the wrong slash |
| `--progress` | Progress for each file |
| `-e "ssh -p 2222"` | Use another SSH port. For `scp` it's `-P 2222` (capital P) |

Official reference: [`scp`](https://man.openbsd.org/scp), [`sftp`](https://man.openbsd.org/sftp), [`rsync`](https://manpages.ubuntu.com/manpages/noble/man1/rsync.1.html), [WinSCP documentation](https://winscp.net/eng/docs/start).

---

## Practice

> Before you start, take a snapshot of `lab-ubu-01`. In Task 3 you change the SSH settings, and a mistake can lock you out.

### Task 1: SSH with a password

1. Create the **Ubuntu Desktop** VM `lab-ubd-01` (or clone your template). Give it the NAT + Host-only adapters.
2. On `lab-ubu-01`, find its Host-only address (`ip a`, look at `enp0s8`) and check that SSH is running:
   ```bash
   sudo systemctl status ssh
   ss -tlnp | grep :22
   ```
3. From `lab-ubd-01`, connect with your password:
   ```bash
   ssh youruser@192.168.56.x
   ```
   > **Ubuntu 22.10 and newer:** SSH starts on demand through `ssh.socket`. Before the first connection, `systemctl status ssh` may say **inactive (dead)** with `TriggeredBy: ssh.socket`. That's normal: check `systemctl status ssh.socket` (it should be **active (listening)**) and `ss -tlnp | grep :22`.

   You'll be asked to confirm the server's fingerprint. Compare it with the fingerprint on the server: `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`. They must match. That's how you know nobody is in the middle.
4. Run a few commands (`hostname`, `whoami`, `uptime`), then `exit`.

### Task 2: SSH with a key

1. On `lab-ubd-01`, generate a key pair. **Set a passphrase.** Every prompt is explained in [Generating a key](#generating-a-key).
   ```bash
   ssh-keygen -t ed25519 -C "youruser@lab-ubd-01"
   ```
   Look at what was created: `ls -l ~/.ssh/`. Which file is private, which is public?
2. Copy the public key to the server:
   ```bash
   ssh-copy-id youruser@192.168.56.x
   ```
3. Connect again. You should be asked for the **key passphrase**, not the account password. On the server, look at `~/.ssh/authorized_keys`, and check its permissions against [the permissions table](#where-the-files-live-and-which-permissions-they-need).
4. Optional: also generate an RSA key (`ssh-keygen -t rsa -b 4096`) and compare its length with the Ed25519 key.

### Task 3: Turn off password logins

Follow [the safe way to change SSH settings](#the-safe-way-to-change-ssh-settings).

1. Open **a second SSH session** and keep it open until the end of the task. If something goes wrong, you can fix it from there.
2. Create your own settings file:
   ```bash
   sudo nano /etc/ssh/sshd_config.d/10-lab.conf
   ```
   ```
   PasswordAuthentication no
   PermitRootLogin no
   ```
   SSH uses the **first** value it finds, and files in `sshd_config.d/` are read in alphabetical order. The `10-` prefix makes sure your file wins over files like `50-cloud-init.conf`.
3. Check the configuration and restart SSH:
   ```bash
   sudo sshd -t && sudo systemctl restart ssh
   ```
4. From a new terminal, check that key login works, and that password login is refused:
   ```bash
   ssh -o PubkeyAuthentication=no youruser@192.168.56.x
   # Expected: Permission denied (publickey).
   ```

### Task 4: Packages and a static IP

1. Update the server and install a few tools you'll use in the course:
   ```bash
   sudo apt update && sudo apt full-upgrade -y
   sudo apt install -y htop tree curl
   ```
   Then remove `tree` with `remove`, and see what `autoremove` would delete.
2. Give the Host-only adapter a static address, so you always know where your server is. Look at the existing files first (see [Look before you change](#look-before-you-change)). Then create a new one:
   ```bash
   sudo nano /etc/netplan/60-hostonly.yaml
   ```
   ```yaml
   network:
     version: 2
     ethernets:
       enp0s8:
         dhcp4: false
         addresses: [192.168.56.10/24]
   ```
   Don't add a gateway: the Host-only network has no internet, and the default route must stay on the NAT adapter. VirtualBox's DHCP gives out `.101` and above, so `.10` won't conflict.

   > **YAML is strict about indentation.** Use **spaces only, never tabs**, and keep the levels exactly as shown (2 spaces per level). Copy the block rather than retyping it. One wrong space gives an `Invalid YAML` error, and `netplan try` will tell you the line number.
3. Apply it safely and check:
   ```bash
   sudo chmod 600 /etc/netplan/60-hostonly.yaml
   sudo netplan try      # rolls back after 120 s if you don't confirm
   ip a show enp0s8
   ip r
   ```
4. Update your **network diagram** and **password database** from 0C1 with the new address.

### Task 5: Connect from Windows

**A. PuTTY**

1. On `lab-win-01`, install [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/). Key formats and conversions are explained in [PuTTY keys and OpenSSH keys](#putty-keys-ppk-and-openssh-keys). Open **PuTTYgen**, generate an **EdDSA (Ed25519)** key, set a passphrase, and save the private key as a `.ppk` file.
2. Copy the text from *Public key for pasting into OpenSSH authorized_keys file*. Add it as a new line to `~/.ssh/authorized_keys` on the server, using your Ubuntu Desktop session (password logins are off now).
3. In PuTTY: **Connection → SSH → Auth → Credentials** → choose your `.ppk` file. Host: `youruser@192.168.56.10`. Save the session under your server's name and connect.

**B. Built-in OpenSSH (PowerShell)**

1. Generate a key: `ssh-keygen -t ed25519`.
2. Windows has no `ssh-copy-id` (other ways: [Putting your public key on a server](#putting-your-public-key-on-a-server)). Add the public key to the server the same way as in step A.2: show it with `Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub`.
3. Connect: `ssh youruser@192.168.56.10`.

### Task 6: Copy files between machines

In lesson 0A1 you'll back up folders from one VM to another. Practise the tools now, using the key from Task 2.

1. On `lab-ubd-01`, create a test folder with a few files:
   ```bash
   mkdir -p ~/lab-files && for i in 1 2 3; do echo "file $i" > ~/lab-files/file$i.txt; done
   ```
2. Copy one file to the server and back with **`scp`**:
   ```bash
   scp ~/lab-files/file1.txt youruser@192.168.56.10:/tmp/
   scp youruser@192.168.56.10:/tmp/file1.txt ~/file1-back.txt
   ```
3. Copy the whole folder with **`rsync`** (install it on both machines if it's missing: `sudo apt install rsync`):
   ```bash
   rsync -av ~/lab-files/ youruser@192.168.56.10:~/lab-files/
   ```
   Change one file and run the same command again. `rsync` copies **only what changed**: that's why backups use it. Now try it **without** the trailing slash after `lab-files` and see where the files end up ([The rsync trailing slash](#the-rsync-trailing-slash)).
4. On Windows, connect with [WinSCP](https://winscp.net/) (use your PuTTY `.ppk` key) and download one of the files.

### Done when

- [ ] You can SSH from Ubuntu Desktop and from Windows (PuTTY and PowerShell) to Ubuntu Server with a key
- [ ] Every private key has a passphrase
- [ ] Password login is refused, root login is off
- [ ] The server is up to date and has a static Host-only IP that survives a reboot
- [ ] You can open, edit, save and exit a file in both nano and vim
- [ ] You copied files to the server with `scp` and `rsync`, using your key
- [ ] Your network diagram and password database are updated
- [ ] `lab-ubu-01` and `lab-ubd-01` have a `lesson-2-done` snapshot (take it after everything above works)

---

## Q&A: check yourself

1. Which port does SSH use by default? Which program listens on it on the server?
2. What is the difference between a private and a public key? Which one goes to the server, and into which file?
3. What does the "authenticity of host can't be established" message mean on the first connection? When should you **not** answer *yes*?
4. Why set a passphrase on a key? What does `ssh-agent` change?
5. Why is Ed25519 recommended over RSA for new keys?
6. What is the difference between `apt update` and `apt upgrade`? Between `remove` and `purge`?
7. What is a repository? Why is adding an unknown repository dangerous?
8. Which commands show a server's IP address, default gateway and DNS servers?
9. Why shouldn't the Host-only adapter have a gateway?
10. What does `netplan try` do that `netplan apply` doesn't?
11. How do you exit `vim` without saving?
12. You turned off password logins, closed all sessions, and your key doesn't work. How do you get back into the VM?
13. Your key worked yesterday. Today SSH ignores it, and `ssh -v` shows the key is offered but refused. You changed nothing except `chmod 777 ~/.ssh` "to fix something". What happened?
14. What does `enp0s8` mean? Why don't modern Linux systems call it `eth1`?
15. You run `rsync -av --delete ~/docs lab-ubu-01:~/backup/` and later `rsync -av --delete ~/docs/ lab-ubu-01:~/backup/`. What happens to the server's `~/backup` folder the second time?
16. What is the difference between the `universe` component and the `noble-security` pocket? Which one do you get security fixes from?

## Discussion question

A colleague asks: "Why do we bother with keys? I'll just set a long password and move SSH to port 2222." What would you answer? Which of these measures really improves security, and which only reduces noise in the logs?

---

## Extra tasks for self-study

- **SSH config.** Create `~/.ssh/config` on your client, so that `ssh lab-ubu-01` is enough (see [the client config file](#the-client-config-file-sshconfig)):
  ```
  Host lab-ubu-01
      HostName 192.168.56.10
      User youruser
      IdentityFile ~/.ssh/id_ed25519
  ```
- **ssh-agent.** Add your key once with `ssh-add`, then connect several times without typing the passphrase. On Windows, enable the *OpenSSH Authentication Agent* service. With PuTTY, use **Pageant**.
- **sftp.** Connect with `sftp youruser@192.168.56.10` and try `ls`, `get`, `put`, `bye`. It's an interactive file manager over SSH.
- **Firewall.** Turn on Ubuntu's firewall without locking yourself out: allow SSH **first**, then enable it.
  ```bash
  sudo ufw allow OpenSSH
  sudo ufw enable
  sudo ufw status verbose
  ```
  Then try `curl http://192.168.56.10` from another VM: there's no web server yet, but notice whether the connection is refused or times out. You'll set up firewalls properly at Level 1.
- **Logs.** See who logged in and who tried to: `sudo journalctl -u ssh`, `last`, `lastb`. Try a wrong password from another VM and find the attempt in the log.
- **NetworkManager.** Set a static Host-only IP on Ubuntu Desktop with `nmcli` instead of the GUI.
- **vimtutor.** Run `vimtutor` and finish the first lessons (about 30 minutes).

---

## Tips and Tricks (TaT)

### Keyboard shortcuts that save time

These work in the Linux terminal (bash), on the console and over SSH:

| Shortcut | What it does |
|---|---|
| `Ctrl+A` / `Ctrl+E` | Jump to the start / end of the line |
| `Ctrl+U` / `Ctrl+K` | Delete everything before / after the cursor |
| `Ctrl+W` | Delete the previous word |
| `Ctrl+L` | Clear the screen (same as `clear`) |
| `Ctrl+R`, then type | Search your command history. `Ctrl+R` again for older matches, `Esc` to stop and edit |
| `Alt+.` | Paste the last argument of the previous command: `mkdir newdir` then `cd Alt+.` |
| `Ctrl+D` | Log out (on an empty line). Closes SSH sessions too |
| `Tab Tab` | Show all possible completions |

### Useful tricks

| Trick | What it does |
|---|---|
| `sudo !!` | Repeats your last command with `sudo`. For when you forgot it, again |
| `cd -` | Jumps back to the folder you were in before |
| `Enter`, `~`, `.` | Kills a frozen SSH session (for example after a network drop or a bad netplan change). Type the three keys in this order. `~?` lists the other escape keys ([escape characters](https://man.openbsd.org/ssh#ESCAPE_CHARACTERS)) |
| `ssh -v` | Shows every step of the connection: which keys are tried and where it fails |
| `ssh-keygen -lv -f ~/.ssh/id_ed25519.pub` | Shows your key's fingerprint as ASCII art ("randomart"), so you can recognise a key at a glance |
| `ssh lab-ubu-01 uptime` | Runs one command on the server without opening a shell |
| `ssh -J lab-ubu-01 user@10.10.10.11` | Connects to a server you can't reach directly, through one you can ([ProxyJump](https://man.openbsd.org/ssh_config#ProxyJump)) |
| `apt list --upgradable` | Shows what `apt upgrade` would update, before you run it |
| `rsync -avn …` | A dry run: see what rsync would copy or delete, without doing it |
| `netplan try` | Your safety net for network changes: it rolls back unless you confirm |
| `sudoedit /etc/file` | Edits a system file with your own editor settings |

### Fun facts

- **SSH was born from an attack.** In 1995 a password sniffer was found on the network of the Helsinki University of Technology. A researcher there, **Tatu Ylönen**, wrote SSH to replace `telnet` and `rlogin`, which sent passwords in clear text.
- **Port 22 is not random.** Ylönen wanted SSH to sit between **FTP (21)** and **Telnet (23)**, the two protocols it was replacing, and asked the internet's number authority for the free port 22. He got it.
- **OpenSSH is already preparing for quantum computers.** Since OpenSSH 9.0 (2022), the default key exchange combines a classic algorithm with a **post-quantum** one, so traffic recorded today can't be decrypted by a quantum computer tomorrow. Your lab uses it without you doing anything: look for `kex` in `ssh -v` output.
- **`scp` isn't really scp any more.** The old SCP protocol had design flaws, so since OpenSSH 9.0 the `scp` command quietly uses **SFTP** underneath. Same command, safer protocol.
- **vi is older than most sysadmins.** Bill Joy wrote `vi` in 1976. Bram Moolenaar released **Vim** ("Vi IMproved") in 1991 and maintained it for over 30 years. "How do I exit Vim?" has been viewed millions of times on Stack Overflow, so you're in good company.
- **nano started as a protest name.** It was written in 1999 as a free replacement for the editor `pico`, and its first name was **TIP**: "TIP isn't Pico".
- **Ubuntu release names** are alliterative animals in alphabetical order: Focal Fossa, Jammy Jellyfish, Noble Numbat… Run `lsb_release -a` to see yours. **Debian**, which Ubuntu is built on, names its releases after *Toy Story* characters, and the unstable branch is always **Sid**, the kid who breaks toys.

### Just for fun

Try these on your lab server. Remove them afterwards with `sudo apt remove` (good practice for Task 4):

- `apt moo` shows a hidden easter egg in `apt` itself. No install needed. Then read the last line of `apt --help`.
- `sudo apt install sl`, then type `sl` instead of `ls`. A steam locomotive crosses your screen to punish the typo.
- `sudo apt install cowsay fortune`, then `fortune | cowsay`. A cow tells you your fortune. Try `cowsay -f tux "Hello from lab-ubu-01"`.
- `sudo apt install figlet`, then `figlet lab-ubu-01`. Put the output in `/etc/motd`, and every SSH login greets you with your server's name in giant letters.
- `sudo apt install cmatrix`, then `cmatrix`. You're in the Matrix. `q` to leave.
- Log in to your server from **all three clients** at once (Ubuntu Desktop, PuTTY, PowerShell) and run `who`. You'll see yourself three times.
- Open `vim`, type `:help 42` and press **Enter**.

### Tip: say it in an interview

Interviewers love candidates with a home lab, but only if they can talk about it. Use your lab as experience: say clearly that it's **your lab**, never pretend it was a production system, and talk about what went wrong and how you fixed it. Problems you solved are worth more than steps you followed.

Use this structure for every answer: **what the task was → what you did → what you learned or would do differently**. Below are typical questions for this lesson, with example answers. Rewrite them in your own words, with your own details: what really happened in *your* lab.

| They ask | You can say |
|---|---|
| "How do you connect to Linux servers?" | "Over SSH with Ed25519 keys protected by a passphrase, from Linux, from PowerShell's built-in OpenSSH and from PuTTY. On my lab server, password and root logins are turned off. I use an `~/.ssh/config` file, so `ssh lab-ubu-01` is enough." |
| "How would you secure SSH on a new server?" | "Keys only, `PasswordAuthentication no` and `PermitRootLogin no` in a file in `sshd_config.d`. Before restarting, I keep a second session open and check the syntax with `sshd -t`, and the effective settings with `sshd -T`. Then I test from a new terminal that a password login is refused." |
| "How do you keep servers up to date?" | "`apt update`, then `apt list --upgradable` to see what will change, then `apt upgrade`. I check whether a reboot is needed. Security updates install automatically with unattended-upgrades, and I know where to find its log." |
| "How do you give a Linux server a static IP?" | "On Ubuntu Server with netplan: a separate YAML file in `/etc/netplan/`, and `netplan try`, which rolls the change back if I lose the connection. In my lab, the Host-only adapter has a static IP without a gateway, so the default route stays on the NAT adapter." |
| "Which editor do you use on servers?" | "nano for quick edits, and enough vim to work on any system where it's the only editor: insert mode, save, quit, search and replace. Before editing a system file I make a backup copy." |
| "How do you copy files between servers?" | "`scp` for a single file, `rsync` for folders and backups, because it copies only what changed. I always do a dry run with `-n` before using `--delete`." |
| "Tell me about a problem you solved." | Choose a real one: a key that SSH ignored because of wrong permissions on `~/.ssh`, an `Invalid YAML` error caused by a tab, or a server you locked yourself out of and got back into through the console. Say how you found the cause, for example with `ssh -v` or the server's log. |

> **Show, don't just tell.** Keep your configs (`sshd_config.d/10-lab.conf`, the netplan file, `~/.ssh/config` without private keys) in your lab repository. Being able to show them in an interview makes your answers believable.

---

## Troubleshooting

### SSH

| Problem | Likely cause and fix |
|---|---|
| `sudo sshd -t` says `Missing privilege separation directory: /run/sshd` | On Ubuntu 22.10+ the directory appears only after SSH has started once. Connect once over SSH, or run `sudo systemctl start ssh`, then test again |
| `Connection refused` | `sshd` isn't running or not installed: `sudo apt install openssh-server`, `sudo systemctl enable --now ssh` |
| `Connection timed out` | Wrong IP, the VMs aren't on the same Host-only network, or a firewall is blocking port 22 (`sudo ufw status`) |
| `Permission denied (publickey)` | The key isn't in `authorized_keys`, you're logging in as the wrong user, or the permissions are too open. Fix with `chmod 700 ~/.ssh` and `chmod 600 ~/.ssh/authorized_keys`. Run `ssh -v` to see which keys are tried |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` | The server's host key changed (reinstalled or cloned VM). If you know why, remove the old entry with `ssh-keygen -R 192.168.56.10`. If you don't know why, stop and investigate |
| Password login still works after Task 3 | Another file sets `PasswordAuthentication yes` first. Check the effective value with `sudo sshd -T \| grep -i passwordauth` |
| `WARNING: UNPROTECTED PRIVATE KEY FILE!` | The private key can be read by others. `chmod 600 ~/.ssh/id_ed25519`. On Windows, the key file must belong only to you: **Properties → Security**, remove other users |
| `Too many authentication failures` | Your agent offered many keys and the server stopped counting. Name the key: `ssh -i ~/.ssh/id_ed25519 -o IdentitiesOnly=yes …`, or set `IdentityFile` in `~/.ssh/config` |
| PuTTY: `Server refused our key` | The public key in `authorized_keys` is in the wrong format or broken into several lines. Copy it again from the PuTTYgen box, as one line |
| SSH still listens on the old port after you changed `Port` | Ubuntu 22.10+: `sudo systemctl daemon-reload && sudo systemctl restart ssh.socket` |

### Packages

| Problem | Likely cause and fix |
|---|---|
| `Could not get lock /var/lib/dpkg/lock-frontend` | Another `apt` process (often automatic updates) is running. Wait a few minutes. Don't delete lock files |
| `E: Unable to locate package …` | Run `sudo apt update` first, check the spelling (`apt search`), or the package is in a component that's not enabled |
| `The following packages have been kept back` | The update needs new dependencies or is being rolled out in phases. Usually safe to wait. To install now: `sudo apt install <package>` |
| `dpkg was interrupted, you must manually run 'sudo dpkg --configure -a'` | An install was stopped (power off, closed terminal). Run exactly that command, then `sudo apt -f install` |
| `Temporary failure resolving 'archive.ubuntu.com'` | No DNS or no internet. Check the NAT adapter, `ip r` (the default route must be on `enp0s3`) and `resolvectl status` |

### Network

| Problem | Likely cause and fix |
|---|---|
| netplan warns `Permissions ... are too open` | `sudo chmod 600 /etc/netplan/*.yaml` |
| netplan: `Invalid YAML` or `found character that cannot start any token` | A tab or wrong indentation on the line it names. Replace tabs with spaces and align the levels as in the example (`cat -A file` shows tabs as `^I`) |
| `netplan try` / `apply` worked, but the address is gone after a reboot | Another file later in alphabetical order overrides yours, or cloud-init rewrote its file. Check `sudo netplan get` |
| The static IP is lost after a reboot | You used `ip addr add`, which is temporary. Put it in a netplan file |
| Internet stopped working after you set the static IP | You added a gateway (`routes` / `gateway4`) on the Host-only adapter. Remove it: the only default route must be on the NAT adapter |
| `ip a` shows the adapter `DOWN` or without an address | Wrong interface name in the YAML (check `ip link`), or the adapter isn't connected in VirtualBox (**Settings → Network → Cable Connected**) |

### Editors and terminal

| Problem | Likely cause and fix |
|---|---|
| Pasted text appears garbled, or `Ctrl+V` prints `^V` | In a Linux terminal paste with `Ctrl+Shift+V`. In PuTTY, right-click |
| Stuck in vim | `Esc`, then `:q!`, `Enter` |
| vim shows `E45: 'readonly' option is set` | You opened a system file without `sudo`. Quit with `:q!` and open it again with `sudo vim` or `sudoedit` |
| nano says `[ Error writing … Permission denied ]` | Same reason: you need `sudo nano`. Your changes are lost when you quit, so copy them first |
| The terminal froze after you pressed `Ctrl+S` | `Ctrl+S` pauses terminal output in many terminals. Press `Ctrl+Q` to resume |
| The terminal prints garbage after you `cat` a binary file | Type `reset` and press `Enter` (even if you can't see what you type) |

---

## Answer key (for mentors)

1. TCP port 22. The `sshd` daemon (service `ssh` on Ubuntu).
2. The private key stays secret on the client. The public key goes to the server, into `~/.ssh/authorized_keys` of the user you log in as.
3. The client doesn't know this server's host key yet. Answer *yes* only after you've checked the fingerprint, and never when you've connected to that server before and the key unexpectedly changed: that may be a man-in-the-middle attack.
4. Without a passphrase, anyone who copies the key file can log in to your servers. The agent keeps the unlocked key in memory, so you type the passphrase once.
5. Shorter keys, faster, a modern design that is harder to misuse. RSA is only secure with long keys (3072+ bits).
6. `update` refreshes package lists, `upgrade` installs newer versions. `remove` keeps config files, `purge` deletes them too.
7. A server that hosts packages. Packages install with root rights, so a malicious or compromised repository can take over the system.
8. `ip a`, `ip r`, `resolvectl status`.
9. There's no router or internet on the Host-only network. A second default route would break internet access through NAT.
10. It applies the configuration and rolls it back automatically unless you confirm within the timeout. That protects you from cutting off your own connection.
11. `Esc`, then `:q!`.
12. Use the VM's console in VirtualBox (local login still uses the password) or restore the snapshot. On a real server, that would be the out-of-band console: iDRAC, iLO, IPMI or the cloud provider's serial console.

13. SSH refuses keys when `~/.ssh` (or the home folder, or `authorized_keys`) is writable by others, because someone else could have added their key. Fix: `chmod 700 ~/.ssh`, `chmod 600 ~/.ssh/authorized_keys`. The server's log (`sudo journalctl -u ssh`) says *bad ownership or modes*.
14. Ethernet, PCI bus 0, slot 8. Names based on the hardware position stay the same after reboots and hardware changes; `eth0`/`eth1` were given in the order cards were detected, which could change.
15. The first command created `~/backup/docs/`. The second copies the **contents** of `docs` straight into `~/backup/`, and `--delete` removes everything in `~/backup/` that isn't in `docs`, including the `docs/` folder from the first run. That's why you run `-n` first.
16. A component says **who maintains** a package (`universe` = the community), a pocket says **which kind of updates** (`noble-security` = security fixes). Security fixes come from the `-security` pocket, for packages in every component, although Canonical guarantees them only for `main` and `restricted` without Ubuntu Pro.

**Discussion:** keys stop brute-force and password reuse attacks. A long password helps, but it's still a secret that travels to the server and can be phished or reused. Changing the port only cuts noise from automated scanners, it's not real protection. Good additions: key-only login, no root login, a firewall that allows SSH only from trusted networks or a VPN, fail2ban, and keeping the server up to date.
