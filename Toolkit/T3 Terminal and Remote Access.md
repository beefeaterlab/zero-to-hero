# T3 · Your Terminal and Remote Access

> 🚧 **Work in progress.** This guide is a draft under review. Content and steps may still change.

| | |
|---|---|
| **Type** | Toolkit guide · [all Toolkit guides](README.md) |
| **When** | With [0C1](../0%20-%20Trainee/0C1%20Virtualize%20Everything.md) and [0L1](../0%20-%20Trainee/0L1%20Linux%20Basics.md). You'll use it in every lesson after that |
| **Time** | 45–60 minutes |
| **You will need** | Your host, and at least one lab VM with SSH (0L1) or RDP (0W1) for the tests |

## Why this guide

From 0L1 on, you spend most of your lab time in a **terminal** connected to a VM, or in a **Remote Desktop** window. 0L1 and 0W1 explain how SSH and RDP work. This guide makes the tools on your **host** comfortable: one terminal with tabs, saved connections, copy and paste that works, files moved between host and VM, and downloads you can trust.

### What you will have at the end

- A good terminal on your host, with a profile for each lab VM.
- An SSH configuration file: `ssh lab-ubu-01` instead of `ssh youruser@192.168.56.10`.
- A saved Remote Desktop connection to `lab-win-01`.
- Files copied between the host and VMs, from the command line and with a graphical tool.
- The habit of checking a download's checksum.

---

## Step 1: A proper terminal

| Host | Use | Notes |
|---|---|---|
| **Windows 11** | **Windows Terminal** (installed by default) with **PowerShell 7** | Tabs, panes, profiles. Install PowerShell 7 next to the built-in Windows PowerShell 5.1: `winget install --id Microsoft.PowerShell --source winget` |
| **macOS** | **Terminal** (built in) | Applications → Utilities → Terminal |
| **Linux** | Your desktop's terminal (GNOME Terminal, Ptyxis, Konsole) | Already there |

**Windows Terminal settings** (`Ctrl+,`):

1. **Startup → Default profile: PowerShell** (the black icon, version 7).
2. **Add a new profile** for each lab VM: name `lab-ubu-01`, command line `ssh lab-ubu-01` (works after Step 3). Now the VM opens from the **⌄** menu in a new tab.

### Copy and paste

| | Copy | Paste |
|---|---|---|
| Windows Terminal | Select text, `Ctrl+C` (or `Ctrl+Shift+C`) | `Ctrl+V`, or right-click |
| macOS Terminal | `Cmd+C` | `Cmd+V` |
| Linux terminals | `Ctrl+Shift+C` | `Ctrl+Shift+V` (and `Ctrl+C` stops a running command instead) |

> **Read before you paste.** A command copied from anywhere runs with your rights the moment you press Enter, and multi-line pastes can run several commands at once. Windows Terminal warns about multi-line pastes; leave that warning on.

## Step 2: Check the SSH client

Every modern host has an OpenSSH client:

```
ssh -V
```

If Windows says *not recognized*: **Settings → System → Optional features → View features → OpenSSH Client → Install**.

Your SSH keys and configuration live in a folder called `.ssh` in your home folder: `C:\Users\<you>\.ssh\` on Windows, `~/.ssh/` on macOS and Linux.

## Step 3: An SSH config file for the lab

Create (or extend) the file `config` in your `.ssh` folder, with no file extension. On Windows: `notepad $HOME\.ssh\config` in PowerShell. Use the user name and key you set up in 0L1.

```
# Settings for every lab machine
Host lab-*
    User youruser
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 60

Host lab-ubu-01
    HostName 192.168.56.10

Host lab-ubd-01
    HostName 192.168.56.11

Host lab-ubu-02
    HostName 192.168.56.12
```

Now:

```
ssh lab-ubu-01
```

- `Host lab-*` gives every machine starting with `lab-` the same user and key. Each machine only needs its address.
- `ServerAliveInterval 60` sends a small "still there?" every minute, so idle sessions aren't dropped.
- If you did 0A1, keep its `backup-target` entry in the same file.

## Step 4: Remote Desktop to Windows

| Host | Client | How |
|---|---|---|
| **Windows** | **Remote Desktop Connection** (`mstsc`), built in | `Win+R` → `mstsc` → Computer `192.168.56.20` → **Show Options** → User name `lab-win-01\labuser` → **Save As** `lab-win-01.rdp` |
| **macOS** | **Windows App** (Microsoft, from the Mac App Store) | **+ → Add PC** → `192.168.56.20`, user account `lab-win-01\labuser` |
| **Linux** | **Remmina** (`sudo apt install remmina`) | **+** → Protocol **RDP**, Server `192.168.56.20`, user name `labuser`, domain `lab-win-01` |

Useful settings in all of them: **display** (full screen or a window size that fits), **clipboard** (copy and paste between host and VM: on by default), **sound** off for a lab.

**Don't save the password in the connection file.** Use KeePassXC's Auto-Type ([T1](T1%20KeePassXC%20-%20Your%20Password%20Database.md)) at the login prompt instead.

## Step 5: Copy files between host and VMs

**From the command line, with `scp`** (it uses your SSH config):

```
scp report.txt lab-ubu-01:~/lab/docs/          # host → VM
scp lab-ubu-01:~/lab/logs/backup.log .           # VM → host (the "." means "here")
scp -r lab-ubu-01:~/lab/scripts ./scripts-copy   # a whole folder
```

For regular or large copies, `rsync` (0A1) is better: it only transfers what changed.

**With a graphical tool:** on Windows, **WinSCP** ([winscp.net](https://winscp.net/eng/download.php)) shows the host and the VM side by side; choose protocol **SFTP**, host `192.168.56.10`, and your key under **Advanced → SSH → Authentication**. On Linux, most file managers connect with the address `sftp://lab-ubu-01/`. On macOS, use `scp` or an SFTP client of your choice.

## Step 6: Check every download

Before you install an ISO or a tool, compare its **SHA-256 checksum** with the one the vendor publishes (0C1 did this for Ubuntu):

| Host | Command |
|---|---|
| Windows (PowerShell) | `Get-FileHash .\ubuntu.iso -Algorithm SHA256` |
| macOS | `shasum -a 256 ubuntu.iso` |
| Linux | `sha256sum ubuntu.iso` |

When the vendor publishes a `SHA256SUMS` file, Linux can check it for you: `sha256sum -c SHA256SUMS --ignore-missing` prints `OK` for each file that matches.

---

## Check that it works

- [ ] Your terminal opens with tabs, and copy and paste work in both directions.
- [ ] `ssh lab-ubu-01` logs you in with your key, no address or user name typed.
- [ ] A saved RDP connection opens `lab-win-01`, and the clipboard works.
- [ ] You copied a file to a VM and back with `scp`, and with a graphical tool.
- [ ] You checked the SHA-256 of one ISO against the vendor's value.

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| `Ctrl+R`, then type part of a command | Searches your command history (Bash and PowerShell 7). `Ctrl+R` again for older matches |
| `Tab` | Completes commands, file names and, with the config file, SSH host names |
| `Enter`, then `~.` | Closes a **frozen** SSH session when nothing else reacts |
| `ssh -v lab-ubu-01` | Shows every step of the connection: which key is tried, where it fails |
| `Alt+Shift+D` in Windows Terminal | Splits the window into two panes, for example two VMs side by side |
| `ssh lab-ubu-01 'df -h /'` | Runs one command on the VM and returns, without an interactive session |
| `mstsc /v:192.168.56.20` | Opens RDP to an address directly from the Run box or a terminal |

### Fun facts

- **"TTY" means teletype.** Early Unix computers were used through electric typewriters that printed every line on paper. Linux still calls terminals `tty` and `pty` (pseudo-terminal).
- **Your terminal pretends to be a 1978 device.** The DEC VT100 terminal defined many of the control codes that colour text and move the cursor, and terminal programs still imitate it today.
- **SSH was written in 1995** by Tatu Ylönen, a Finnish researcher, after a password-sniffing attack on his university network. It replaced Telnet, which sent passwords as plain text.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "How do you connect to your servers?" | "SSH with keys, and an SSH config file so every server has a short name, its user and its key. For Windows, RDP with saved connections and the password from my password manager. In my lab I can open any VM with one command or one click." |
| "How do you know a downloaded installer is genuine?" | "I compare its SHA-256 checksum with the one on the vendor's site, from the official download page only. I do it for every ISO in my lab." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| `ssh: Could not resolve hostname lab-ubu-01` | The config file isn't found or has a typo. Check its name is exactly `config` with no `.txt`, and in the `.ssh` folder of your user |
| `Bad owner or permissions on ~/.ssh/config` (Linux, macOS) | `chmod 600 ~/.ssh/config` |
| SSH asks for a password although you have a key | Wrong `IdentityFile` or user. Run `ssh -v` and read which keys are offered |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` | The VM was rebuilt and has new host keys. If you know why, remove the old entry: `ssh-keygen -R 192.168.56.10` |
| RDP: *The user account is not authorized for remote login* | The user isn't in **Remote Desktop Users** on the VM (0W1) |
| RDP clipboard doesn't work | Clipboard redirection off in the client. On Windows, restarting `rdpclip.exe` in the VM often helps |
| `scp`: *No such file or directory* | Paths on the VM are case-sensitive, and `~` means the VM user's home folder |
| Checksums differ | The download is incomplete or not genuine. Delete it and download again from the official page |

## Official documentation

- Microsoft: [Windows Terminal](https://learn.microsoft.com/windows/terminal/) · [Installing PowerShell on Windows](https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-windows) · [OpenSSH for Windows](https://learn.microsoft.com/windows-server/administration/openssh/openssh_install_firstuse) · [Remote Desktop clients](https://learn.microsoft.com/windows-server/remote/remote-desktop-services/clients/remote-desktop-clients) · [Windows App](https://learn.microsoft.com/windows-app/overview) · [`Get-FileHash`](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/get-filehash)
- Ubuntu: [`ssh_config(5)`](https://manpages.ubuntu.com/manpages/noble/en/man5/ssh_config.5.html) · [`scp(1)`](https://manpages.ubuntu.com/manpages/noble/en/man1/scp.1.html)
- [Remmina](https://remmina.org/) · [WinSCP documentation](https://winscp.net/eng/docs/start)
