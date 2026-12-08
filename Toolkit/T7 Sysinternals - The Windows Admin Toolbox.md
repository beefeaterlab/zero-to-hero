# T7 · Sysinternals: The Windows Admin Toolbox

> 🚧 **Work in progress.** This guide is a draft under review. Content and steps may still change.

| | |
|---|---|
| **Type** | Toolkit guide · [all Toolkit guides](README.md) |
| **When** | After [0W1](../0%20-%20Trainee/0W1%20Windows%20Basics.md), and throughout the Windows and Security tracks in Levels 1 and 2 |
| **Time** | 1–1.5 hours |
| **You will need** | `lab-win-01` with a snapshot, signed in as `labadmin` (0W1) |

## Why this tool

Task Manager and Resource Monitor (0W1) answer "what is running and how busy is it". Windows admins quickly need more: *which* program locks this file, what starts automatically and from where, which process talks to that IP, what a program reads and writes. **Sysinternals** is a free set of tools from Microsoft that answers exactly those questions. Support, admin and security teams use them every day.

### What you will have at the end

- The Sysinternals Suite on `lab-win-01`.
- Hands-on experience with the six tools you'll use most: **Process Explorer**, **Autoruns**, **TCPView**, **Process Monitor**, **PsExec** and **BgInfo**.
- A saved **Autoruns baseline** of your clean VM, to compare with later.

Take a snapshot of `lab-win-01` first: `T7-before`.

---

## Step 1: Get the tools

Official source only: [Sysinternals Suite](https://learn.microsoft.com/sysinternals/downloads/sysinternals-suite) on Microsoft Learn.

1. Download **Sysinternals Suite** (the ZIP).
2. Extract it to `C:\Tools\Sysinternals`.
3. Optional: add that folder to the system `PATH` (**Settings → System → About → Advanced system settings → Environment Variables**), so you can start tools by name from any terminal.

Each tool asks you to accept its license (EULA) the first time. The suite is also in the **Microsoft Store** as *Sysinternals Suite*, which keeps it updated.

## Step 2: Process Explorer: Task Manager with X-ray vision

Start `procexp64.exe` (right-click → **Run as administrator** to see everything).

| Do this | Learn |
|---|---|
| Look at the **tree** | Which process started which. `explorer.exe` starts the programs you open; services hang under `services.exe` |
| **Options → Verify Image Signatures**, then add the **Verified Signer** column (**View → Select Columns**) | Who signed each program. Unsigned programs in odd folders are worth a closer look |
| Double-click a process → **TCP/IP**, **Strings**, **Image** tabs | Its network connections, its command line, its file path |
| Open a file in Notepad, then **Find → Find Handle or DLL** (`Ctrl+F`) and search for its name | Which process has a file open: the classic answer to *"file is in use and can't be deleted"* |
| **Options → Replace Task Manager** | `Ctrl+Shift+Esc` opens Process Explorer. Optional; easy to undo there |

## Step 3: Autoruns: everything that starts by itself

Start `Autoruns64.exe` as administrator. It lists everything Windows starts automatically: the Run keys in the registry, startup folders, services, scheduled tasks, drivers, browser add-ons and much more. Malware hides here; so do the reasons for a slow login.

1. **Options → Hide Microsoft Entries** (and **Hide Windows Entries**): what's left was added by other software.
2. Look at the **Logon**, **Services** and **Scheduled Tasks** tabs. For each entry: publisher, path, and whether the file exists.
3. **Unticking** an entry disables it (reversibly). Deleting it is permanent: don't, in the lab.
4. **Save a baseline:** **File → Save** → `C:\Tools\autoruns-baseline.arn`. Later, after installing software or when something seems wrong: **File → Compare** with the baseline. New entries are highlighted. This is a simple, real security technique, connecting to 0S1.

## Step 4: TCPView: which process is talking to whom

Start `tcpview64.exe`. Every TCP and UDP connection and listening port, with the **process** that owns it.

- Connect to `lab-win-01` over **RDP** from your host. Find the connection on port **3389**, from `192.168.56.1`, owned by `svchost.exe` (the Remote Desktop service).
- Open a website in Edge and watch connections appear (green) and close (red).
- Right-click a connection → **Close Connection**, or the process → **End Process**.

The command-line equivalent: `Get-NetTCPConnection | Sort-Object State` in PowerShell, or `netstat -ano`.

## Step 5: Process Monitor: what a program actually does

Start `Procmon64.exe`. It records **every** file, registry, network and process event in real time: hundreds of thousands per minute. The skill is filtering.

1. Stop the capture immediately (`Ctrl+E`), and clear it (`Ctrl+X`).
2. **Filter** (`Ctrl+L`): **Process Name** **is** `notepad.exe` → **Include** → **Add** → **OK**.
3. Start capturing (`Ctrl+E`), open Notepad, type something, save it as `C:\Users\labadmin\Desktop\procmon-test.txt`, close Notepad. Stop capturing.
4. Find the **WriteFile** event for your file, and the **RegQueryValue** events where Notepad reads its settings.

Typical real-world use: a program fails with "access denied" without saying where. Procmon shows the exact file or registry key with the result **ACCESS DENIED**.

## Step 6: PsExec: run commands elsewhere, or as SYSTEM

`PsExec` runs a program on a remote computer, or as another account. In Level 1, with a domain, you'll use it remotely. In the lab, see the most powerful local account:

```powershell
# in a terminal run as administrator
C:\Tools\Sysinternals\PsExec64.exe -s -i cmd.exe
```

In the new window: `whoami` → `nt authority\system`. **SYSTEM** has more rights than any administrator. Close the window when you're done.

> **PsExec is also used by attackers** to move between computers, so antivirus and EDR tools often flag or block it, and many companies allow it only for admins. Use it only on systems you're responsible for.

## Step 7: BgInfo: know which VM you're on

Run `Bginfo64.exe` → **Apply**. The desktop now shows the computer name, IP addresses, OS version and more. When you have several Windows VMs or RDP sessions open, you'll always know which one you're in. Companies often show the same on every server.

---

## Check that it works

- [ ] You found which process held a file open with Process Explorer.
- [ ] `C:\Tools\autoruns-baseline.arn` exists, and **Compare** with it works.
- [ ] You found your RDP connection in TCPView.
- [ ] You filtered a Procmon capture down to one program and found a file write.
- [ ] `whoami` in a PsExec window returned `nt authority\system`.
- [ ] BgInfo shows the computer name and IP on the desktop.

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| `\\live.sysinternals.com\tools\procexp64.exe` | Run any tool straight from Microsoft's server, without installing: handy on a machine you're only visiting |
| Process Explorer: **Options → VirusTotal.com → Check VirusTotal.com** | Checks every running program's hash against VirusTotal. Sends hashes to an outside service: fine for your lab, ask first at work |
| Process Explorer: drag the **target** icon onto a window | Shows which process owns that window: find the program behind a mystery pop-up |
| Autoruns: **Entry → Jump to Entry** | Opens the registry key or folder where the entry lives |
| Procmon: **Tools → Process Tree** | Every process that ran during the capture, with command lines |
| Procmon: **Options → Enable Boot Logging** | Records what happens during the next boot: for slow startups |
| `sigcheck -u -e C:\Windows\System32` | Lists unsigned executables in a folder |

### Fun facts

- **Sysinternals started as a hobby website.** Mark Russinovich and Bryce Cogswell published the first tools in 1996. Microsoft bought their company in 2006, and Russinovich later became the technical leader of Microsoft Azure.
- **Process Monitor replaced two older tools,** Filemon and Regmon, which watched files and the registry separately.
- **Sysinternals tools found a famous rootkit.** In 2005, Russinovich used his tools to discover that music CDs from a major record label secretly installed hidden software on Windows PCs. The story made worldwide news.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "A user can't delete a file: *it's open in another program*. What do you do?" | "Process Explorer, **Find Handle**, search for the file name: it shows the exact process. Then close that program properly, or end the process if it's hung. I've practised it in my lab." |
| "How would you check a Windows PC for suspicious startup items?" | "Autoruns, with Microsoft entries hidden and signatures verified. Ideally compared against a baseline from a clean machine; I keep one for my lab VM and compare after installing software." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| A tool shows little or *access denied* | Not running as administrator. Right-click → **Run as administrator** |
| Windows Defender warns about PsExec | It's flagged as a hacking tool by some products. In your lab, allow it after checking it came from Microsoft (Process Explorer shows the signature) |
| Procmon is unusable, millions of events | No filter. Stop, clear, add a filter for the process, capture for seconds, not minutes |
| `\\live.sysinternals.com` doesn't open | The WebClient service is off or the network blocks it. Download the suite instead |
| BgInfo text disappears after sign-out | It only sets the wallpaper once. Put a shortcut with `Bginfo64.exe /timer:0` in the startup folder (`shell:startup`) |

## Official documentation

- [Sysinternals overview](https://learn.microsoft.com/sysinternals/) · [Sysinternals Suite](https://learn.microsoft.com/sysinternals/downloads/sysinternals-suite) · [All downloads](https://learn.microsoft.com/sysinternals/downloads/)
- [Process Explorer](https://learn.microsoft.com/sysinternals/downloads/process-explorer) · [Autoruns](https://learn.microsoft.com/sysinternals/downloads/autoruns) · [TCPView](https://learn.microsoft.com/sysinternals/downloads/tcpview) · [Process Monitor](https://learn.microsoft.com/sysinternals/downloads/procmon) · [PsExec](https://learn.microsoft.com/sysinternals/downloads/psexec) · [BgInfo](https://learn.microsoft.com/sysinternals/downloads/bginfo)
