# 0W1 · Windows Basics: Accounts, Remote Desktop, Monitoring

| | |
|---|---|
| **Level** | 0 · Trainee |
| **Tracks** | Windows & AD (main) · Monitoring & Backup · Security |
| **Target audience** | Beginners who have finished 0C1 and have a working Windows 11 VM |
| **Prerequisites** | [0C1 · Virtualize Everything](0C1%20Virtualize%20Everything.md): the Windows 11 VM `lab-win-01` (Pro, Enterprise or Education) with NAT + Host-only adapters and a `clean-install` snapshot. [0L1](0L1%20Linux%20Basics.md) is recommended but not required |
| **Time** | 7–9 hours (theory 2–3 h, practice 5–6 h) |
| **You will need** | Nothing new: the VMs from 0C1. Ubuntu Server `lab-ubu-01` is used once, to test the network |

## Lesson objective

Learn to look after a Windows computer the way helpdesk and system administrators do: know what you're running, give people the right accounts, let them in remotely, and find out what's slowing the machine down.

By the end of this lesson you can:

- tell Windows editions and versions apart, and find which one a computer runs;
- find any setting quickly: the Settings app, Control Panel and the admin consoles;
- create local users and groups, and explain why daily work happens in a standard account;
- turn on Remote Desktop safely and let a non-admin user connect;
- give Windows a static IP address and allow it through the firewall for `ping`;
- find what's using CPU, memory, disk or network, and read the basic event logs;
- say where Windows keeps programs, settings and user data.

### What you will have at the end

| Result | Used in |
|---|---|
| `lab-win-01` with a **static IP** `192.168.56.20` on the Host-only network, set to the **Private** network profile and answering `ping` | 0N1, 1W1: every Windows lesson knows where this machine is |
| Two new local accounts: **`labuser`** (standard user, for daily work) and **`labadmin`** (administrator, for admin tasks only) | 0S1 and 1W1, where you compare local and domain accounts |
| **Remote Desktop** with Network Level Authentication, open to `labuser` through the *Remote Desktop Users* group | Connecting to every Windows machine in the course |
| A saved `.rdp` connection file for `lab-win-01` | One double-click instead of typing the address |
| A **baseline** of normal CPU, memory and disk use for the VM | Recognising "slow" later, in monitoring lessons |
| A `0W1-done` snapshot | A safe point to return to |
| Updated network diagram and password database | Kept up to date for the whole course |

## Before you start

### You should already be able to

- Everything from [0C1](0C1%20Virtualize%20Everything.md): start and stop VMs, take and restore snapshots, connect to `lab-win-01` over RDP from your host.
- Use a mouse and keyboard in Windows: Start menu, File Explorer, copy and paste.
- Type a command exactly and read its output, in PowerShell or Command Prompt.

You **don't** need to know PowerShell: every command in this lesson is given in full. PowerShell gets its own lesson in Level 1 (1A2).

### Quick self-check

- [ ] `lab-win-01` runs **Windows 11 Pro, Enterprise or Education**, not Home (Home can't accept Remote Desktop).
- [ ] The VM has a `clean-install` snapshot.
- [ ] I can connect to it over RDP from my host (0C1, Task 3).
- [ ] If it's an evaluation version, I know how many days are left (Task 1 shows how).

## Your lab for this lesson

```
              Host-only network 192.168.56.0/24
   ┌──────────────────┬─────────────────────┬────────────────────┐
   │                  │                     │                    │
 Host            lab-ubu-01            lab-ubd-01            lab-win-01
 192.168.56.1    Ubuntu Server         Ubuntu Desktop        Windows 11
 RDP client      192.168.56.10         (from 0L1, optional)  192.168.56.20 (static, Task 2)
                 tests ping                                  RDP for labuser
```

Each VM also has a NAT adapter for internet access. The IP plan for the lab: `.1` host, `.10–.19` Linux, `.20–.29` Windows, `.101` and up from VirtualBox DHCP.

---

## Theory

Everything you need for this lesson is in this file. **Theory** explains how Windows is organised: editions, settings, accounts, Remote Desktop, folders and monitoring tools. The **[Step-by-step guide](#step-by-step-guide)** after it shows how to do each job, and the **Practice** tasks refer to it. Official Microsoft documentation is linked in every section for more detail.

### Windows editions and versions

**Official documentation:** [Windows 11 release information](https://learn.microsoft.com/windows/release-health/windows11-release-information) · [Windows Enterprise LTSC](https://learn.microsoft.com/windows/whats-new/ltsc/overview)

An **edition** says which features you get. A **version** says how new it is. Both matter when you support a computer.

| Edition | Who uses it | What matters for an admin |
|---|---|---|
| **Home** | Consumers | **Can't** join a domain, **can't** host Remote Desktop, no Group Policy editor, no `lusrmgr.msc`. If a company laptop runs Home, that's the first problem to fix |
| **Pro** | Small businesses, enthusiasts | Domain join, Remote Desktop host, BitLocker, Group Policy, Hyper-V |
| **Enterprise** | Companies with volume licensing | Everything in Pro plus security and management features, and a **longer support period**. Your lab VM probably runs its evaluation version |
| **Education** | Schools and universities | Practically Enterprise, for schools |
| **Enterprise LTSC** | Machines that must not change: medical devices, factory PCs, kiosks | Security updates for many years, but **no** new features and no Microsoft Store |
| **Windows Server** | Servers (Level 1 and up) | Standard and Datacenter editions, with or without a desktop |

**Versions.** Windows 11 gets one **feature update** a year, in the second half of the year, named after it: **24H2**, **25H2** and so on. Each version is supported for **24 months** on Home and Pro and **36 months** on Enterprise and Education. Separately, **security updates** come every month on the second Tuesday, known as *Patch Tuesday*.

The **build number** (for example 26100) tells you exactly which version and update level a computer has. Helpdesk tickets and Microsoft's documentation often refer to builds.

> **Windows 10 reached end of support on 14 October 2025.** It no longer gets security updates unless the company pays for Extended Security Updates. If you find Windows 10 in a company, that's a risk to report.

### Where settings live

Windows has three generations of settings, and you need all three:

| Tool | How to open | What it's for |
|---|---|---|
| **Settings app** | `Win+I` | The modern interface. Most everyday settings: network, accounts, updates, Remote Desktop |
| **Control Panel** | `control` | The classic interface. Some settings exist only here, and many admins find it faster |
| **Admin consoles (MMC)** | names ending in `.msc` | The tools admins use every day. They also work against **remote** computers |

Open them all the same way: press `Win+R`, type the name, press **Enter**. Learn these by heart, because they're faster than any menu:

| Type in `Win+R` | Opens |
|---|---|
| `lusrmgr.msc` | Local Users and Groups (not on Home) |
| `compmgmt.msc` | Computer Management: users, disks, services, event logs and shared folders in one window |
| `services.msc` | Services: start, stop and set background services to start automatically |
| `eventvwr.msc` | Event Viewer: the logs |
| `devmgmt.msc` | Device Manager: hardware and drivers |
| `diskmgmt.msc` | Disk Management: disks, partitions, drive letters |
| `wf.msc` | Windows Defender Firewall with Advanced Security |
| `taskschd.msc` | Task Scheduler: Windows' equivalent of `cron` |
| `ncpa.cpl` | Network Connections: all network adapters |
| `sysdm.cpl` | System Properties: computer name, domain, Remote Desktop, environment variables |
| `appwiz.cpl` | Programs and Features: uninstall software |
| `resmon` | Resource Monitor |
| `msinfo32` | System Information: hardware, drivers, BIOS, all in one report |
| `winver` | A small window with the edition, version and build |

**`Win+X`**, or right-click on the Start button, opens a menu with most admin tools: Terminal (Admin), Device Manager, Disk Management, Computer Management, Event Viewer and more.

### Accounts and groups

**Official documentation:** [Local accounts](https://learn.microsoft.com/windows/security/identity-protection/access-control/local-accounts) · [Security identifiers](https://learn.microsoft.com/windows/security/identity-protection/access-control/security-identifiers)

A Windows computer can let in four kinds of accounts:

| Account type | Where it's stored | Where you'll meet it |
|---|---|---|
| **Local account** | On this computer only | Home labs, standalone computers, emergency admin accounts. This lesson |
| **Microsoft account** | Microsoft's cloud (`someone@outlook.com`) | Home computers. Windows setup pushes you towards it |
| **Domain account** | Active Directory on the company's servers | Companies with an office network. Lesson 1W1 |
| **Microsoft Entra ID account** | Microsoft's cloud, for organisations | Companies using Microsoft 365. Lessons 1I1 and 2W2 |

Windows creates some accounts by itself:

| Account | State | Notes |
|---|---|---|
| **Administrator** | Disabled | The built-in admin. Setup disables it and makes your own account an administrator instead. Can't be deleted, only renamed or disabled |
| **Guest** | Disabled | For anonymous visitors. Keep it disabled |
| **DefaultAccount** | Disabled | Used internally by Windows |
| **SYSTEM**, **LOCAL SERVICE**, **NETWORK SERVICE** | Not for people | Accounts that services run as. **SYSTEM** has even more power than an administrator |

**Groups** give rights to many accounts at once. Rights go to groups, people go into groups. The local groups you'll use:

| Group | Members can… |
|---|---|
| **Administrators** | Do anything on this computer |
| **Users** | Work normally: run programs, save their own files. Can't install software for everyone or change system settings |
| **Remote Desktop Users** | Sign in through Remote Desktop (administrators can anyway) |
| **Event Log Readers** | Read the event logs without being admins |
| **Backup Operators** | Back up and restore any files, even ones they can't open |
| **Guests** | Almost nothing |
| **Power Users** | Nothing extra. Kept only for compatibility with very old software |

**Names change, SIDs don't.** Behind every account and group is a **security identifier (SID)**, for example `S-1-5-21-…-1001`. Windows uses the SID, not the name, for permissions. Renaming `Administrator` doesn't change its SID, which always ends in **-500**. That's also why recreating a deleted user with the same name doesn't give back their access: it's a new SID.

### Administrator or standard user? User Account Control

**Official documentation:** [How User Account Control works](https://learn.microsoft.com/windows/security/application-security/application-control/user-account-control/how-it-works)

When an administrator signs in, Windows still gives their programs **standard user rights**. Only when something needs admin rights does Windows ask: this is **User Account Control (UAC)**.

| You are… | UAC shows… | What you do |
|---|---|---|
| A member of **Administrators** | A **consent prompt**: "Do you want to allow this app to make changes?" | Click **Yes** |
| A **standard user** | A **credential prompt**: asks for an administrator's name and password | Someone with an admin account types it in |

Microsoft's recommendation, and the rule in every well-run company: **work in a standard account every day, and use a separate admin account only for admin tasks.** Malware, a bad link or a mistyped command can only do as much damage as the account that runs it. Most attacks on office computers start with a user who had local admin rights.

The **shield icon** on a button (for example *Change date and time*) means that action needs admin rights and will show a UAC prompt.

> **Never turn UAC off**, even when its prompts annoy you. Lowering the slider to *Never notify* doesn't make you faster, it makes every program you run an administrator.

### Remote Desktop

**Official documentation:** [Enable Remote Desktop on your PC](https://learn.microsoft.com/windows-server/remote/remote-desktop-services/remotepc/remote-desktop-allow-access) · [Understanding the Remote Desktop Protocol](https://learn.microsoft.com/troubleshoot/windows-server/remote/understanding-remote-desktop-protocol)

**Remote Desktop Protocol (RDP)** shows a Windows computer's desktop on another device, over the network. It listens on **TCP and UDP port 3389**.

| Fact | Why it matters |
|---|---|
| **Pro, Enterprise and Education** can host RDP. **Home** can only connect *to* other computers | Check the edition first when "RDP doesn't work" |
| Members of **Administrators** and **Remote Desktop Users** can sign in | Give normal users RDP through the group, never by making them admins |
| **Network Level Authentication (NLA)** checks your password **before** the session starts | Without it, anyone can reach the Windows sign-in screen and attackers can attack it. Keep NLA on |
| Windows 11 allows **one** session at a time | If you connect while someone is signed in at the screen, their session is locked |
| RDP should **never** be open to the internet | It's one of the most attacked services. From outside, use a VPN (lesson 2N3) |

**Clients:** **Remote Desktop Connection** (`mstsc`) on Windows; **[Windows App](https://learn.microsoft.com/windows-app/overview)** on macOS, iOS, Android and the web; **Remmina** on Linux (`sudo apt install remmina`).

### Where Windows keeps things

**Official documentation:** [Known folders](https://learn.microsoft.com/windows/win32/shell/knownfolderid)

| Folder | What's inside | Environment variable |
|---|---|---|
| `C:\Windows` | Windows itself. `System32` holds the system programs and tools | `%SystemRoot%` |
| `C:\Program Files` | 64-bit programs | `%ProgramFiles%` |
| `C:\Program Files (x86)` | 32-bit programs | `%ProgramFiles(x86)%` |
| `C:\ProgramData` (hidden) | Settings and data programs share between all users | `%ProgramData%` |
| `C:\Users\<name>` | Each user's **profile**: Desktop, Documents, Downloads, Pictures | `%USERPROFILE%` |
| `C:\Users\<name>\AppData\Roaming` (hidden) | User settings that follow the user to other computers in a domain | `%APPDATA%` |
| `C:\Users\<name>\AppData\Local` (hidden) | User settings and caches that stay on this computer | `%LOCALAPPDATA%` |
| `C:\Users\<name>\AppData\Local\Temp` | Temporary files. A common place to free disk space | `%TEMP%` |
| `C:\Users\Public` | Files shared between all users of this computer | `%PUBLIC%` |

A user's profile is created the **first time** they sign in, which is why the first sign-in takes longer.

Settings that aren't in files live in the **registry**: a database with two main parts, `HKEY_LOCAL_MACHINE` (`HKLM`, the whole computer) and `HKEY_CURRENT_USER` (`HKCU`, the user who's signed in). You'll only *look* at the registry in this course for now. Editing it without a backup is a classic way to break Windows.

> **Linux ↔ Windows:** `/etc` ≈ registry and `ProgramData`, `/home/user` ≈ `C:\Users\user`, `/usr/bin` ≈ `System32` and `Program Files`, `/var/log` ≈ Event Viewer, `/tmp` ≈ `%TEMP%`.

### Monitoring a Windows computer

"The computer is slow" is the most common helpdesk ticket. These built-in tools find the cause:

| Tool | Open with | Answers the question |
|---|---|---|
| **Task Manager** | `Ctrl+Shift+Esc` | Which program uses the most CPU, memory, disk or network **right now**? What starts at sign-in? |
| **Resource Monitor** | `resmon`, or Task Manager → Performance → **⋯** → Resource Monitor | **Which file** is a program writing? **Which address** is it talking to? **Who has this file open?** |
| **Event Viewer** | `eventvwr.msc` | What happened, and when? Errors, crashes, sign-ins |
| **Reliability Monitor** | `perfmon /rel` | What went wrong over the **last weeks**, day by day? Crashes, failed updates, installs |
| **Performance Monitor** | `perfmon` | Detailed counters over time, for deeper analysis (Level 2) |

**Event Viewer basics.** The logs you'll use most are under **Windows Logs**:

| Log | Contains |
|---|---|
| **System** | Windows itself: drivers, services, shutdowns, disk errors |
| **Application** | Programs: crashes, errors, installer messages |
| **Security** | Sign-ins (successful and failed), account changes, audit events. Only admins can read it |

Each event has a **level** (Information, Warning, Error, Critical), a **source** and an **Event ID**. The ID is what you search for. Four worth remembering now:

| Event ID | Log | Meaning |
|---|---|---|
| **4624** | Security | Successful sign-in |
| **4625** | Security | **Failed** sign-in (wrong password, unknown user) |
| **4720** | Security | A user account was created |
| **6008** | System | The previous shutdown was unexpected (crash, power cut, VM switched off) |

> **Linux ↔ Windows:** Task Manager ≈ `htop`, Event Viewer ≈ `journalctl`, Services ≈ `systemctl`, Task Scheduler ≈ `cron`.

---

## Step-by-step guide

Use this guide during the practice, and whenever you set up a Windows computer. It's written for Windows 11, version 24H2 and newer. Menu names can differ slightly between updates, but the settings are the same.

### Checking what you're running

| What | How |
|---|---|
| Edition, version, build | `Win+R` → `winver` |
| The same, plus hardware | **Settings → System → About** |
| Everything in text, including install date, last boot and network cards | `systeminfo` in Terminal |
| Evaluation or license expiry date | `slmgr /xpr` ([`slmgr` options](https://learn.microsoft.com/windows-server/get-started/activation-slmgr-vbs-options)) |
| Detailed licensing information | `slmgr /dlv` |

### Managing local users and groups

#### With the Settings app (any edition)

1. **Settings → Accounts → Other users → Add account**.
2. Click **I don't have this person's sign-in information**, then **Add a user without a Microsoft account**.
3. Enter the user name, a password and three security questions. Store everything in your password database.
4. The new account is a **standard user**. To make it an administrator: select it → **Change account type** → **Administrator**.

#### With Local Users and Groups (Pro, Enterprise, Education)

`Win+R` → `lusrmgr.msc`:

- **Users → right-click → New User**: name, full name, password. Untick **User must change password at next logon** for lab accounts, or leave it ticked when you create an account for someone else (they choose their own password).
- **Groups → double-click a group → Add**: type the user name → **Check Names** → **OK**.
- **Right-click a user → Properties**: disable the account (*Account is disabled*), see its groups (*Member Of*), or reset its password (**Set Password**).

#### From the command line

Open **Terminal (Admin)** (`Win+X` → *Terminal (Admin)*). The classic `net` commands work in any terminal:

```powershell
net user                                   # list local users
net user labuser                           # details: groups, last sign-in, password age
net user labuser * /add                    # create a user, asks for the password twice
net localgroup                             # list local groups
net localgroup Administrators              # members of a group
net localgroup "Remote Desktop Users" labuser /add
net user labuser /active:no                # disable an account
```

The PowerShell way, which you'll use more from Level 1:

```powershell
Get-LocalUser
$pw = Read-Host -AsSecureString "Password for labadmin"
New-LocalUser -Name labadmin -Password $pw -FullName "Lab administrator"
Add-LocalGroupMember -Group Administrators -Member labadmin
Get-LocalGroupMember -Group Administrators
```

Official reference: [Microsoft.PowerShell.LocalAccounts](https://learn.microsoft.com/powershell/module/microsoft.powershell.localaccounts/).

#### Who am I, and what can I do?

```powershell
whoami                 # lab-win-01\labuser
whoami /groups         # every group, and whether the token is elevated
```

In an **elevated** (admin) terminal, `whoami /groups` lists `BUILTIN\Administrators` as *Enabled group* and shows *Mandatory Label\High Mandatory Level*. In a normal one, you see *Medium Mandatory Level*. That's UAC in action. Reference: [`whoami`](https://learn.microsoft.com/windows-server/administration/windows-commands/whoami).

#### Running one program as administrator

| Situation | How |
|---|---|
| You're an admin | Right-click the program → **Run as administrator**, or `Ctrl+Shift+Enter` after typing its name in Start |
| You're a standard user | The same. UAC asks for an admin's name and password (for example `labadmin`) |
| Run a program as another user | `Shift`+right-click → **Run as different user**, or `runas /user:labadmin cmd` |

### Setting up Remote Desktop properly

1. **Settings → System → Remote Desktop** (or `Win+R` → `ms-settings:remotedesktop`) → **Remote Desktop: On** → **Confirm**.
2. Open the arrow next to the switch, and check that **Require devices to use Network Level Authentication to connect** is ticked.
3. Note the **PC name** shown on the page.
4. **Remote Desktop users** → **Add** → type `labuser` → **OK**. This adds the user to the *Remote Desktop Users* group.
5. Turning RDP on also enables the **Remote Desktop** rules in the firewall. Check: `Get-NetFirewallRule -DisplayGroup "Remote Desktop" | Select-Object DisplayName, Enabled`.

**Is it listening?** On the Windows VM: `Get-NetTCPConnection -LocalPort 3389 -State Listen`. From another Windows computer: `Test-NetConnection 192.168.56.20 -Port 3389` (`TcpTestSucceeded : True` means the port is open). From Linux: `nc -zv 192.168.56.20 3389`.

#### Connecting with Remote Desktop Connection (`mstsc`)

1. `Win+R` → `mstsc` → **Show Options**.
2. **General:** Computer `192.168.56.20`, User name `lab-win-01\labuser`. The part before `\` says **which computer's** account it is. `.\labuser` means "a local account on the computer I'm connecting to".
3. **Display:** choose a window size, or full screen.
4. **Local Resources:** tick **Clipboard** to copy and paste between your computer and the VM. Under **More…** you can share your drives. Leave drives off unless you need them.
5. **General → Save As…** → `lab-win-01.rdp`. Next time, just double-click the file.

| Key in an RDP session | What it does |
|---|---|
| `Ctrl+Alt+End` | Sends **Ctrl+Alt+Del** to the remote computer (the real keys go to your own) |
| `Ctrl+Alt+Break` | Full screen on/off |
| `Ctrl+Alt+Home` | Gives the keyboard back to the connection bar in full screen |

**Sign out, don't just close the window.** Closing the RDP window only *disconnects*: your session and its programs keep running on the remote computer. Use **Start → your name → Sign out** when you're done.

### Static IP, network profile and ping

#### Find the Host-only adapter

Windows names adapters *Ethernet*, *Ethernet 2*, and so on. Match them by **MAC address**: `ipconfig /all` in Windows shows *Physical Address*, and VirtualBox shows it in **Settings → Network → Adapter 2 → Advanced → MAC Address**. VirtualBox writes it without dashes.

Make life easier: `Win+R` → `ncpa.cpl` → right-click the adapter → **Rename** → `Host-only`, and the other one `NAT`.

#### Set the static address

**Settings → Network & internet → Ethernet → choose the Host-only adapter → IP assignment → Edit → Manual → IPv4: On**:

| Field | Value |
|---|---|
| IP address | `192.168.56.20` |
| Subnet mask (or prefix length) | `255.255.255.0` (`24`) |
| Gateway | **Empty**: the internet goes through the NAT adapter |
| Preferred DNS | **Empty** |

The same in PowerShell (as admin):

```powershell
New-NetIPAddress -InterfaceAlias "Host-only" -IPAddress 192.168.56.20 -PrefixLength 24
Get-NetIPAddress -InterfaceAlias "Host-only" -AddressFamily IPv4
```

Reference: [`New-NetIPAddress`](https://learn.microsoft.com/powershell/module/nettcpip/new-netipaddress).

#### Network profile: Public or Private

Windows Defender Firewall has three **profiles**: **Domain** (a company network with a domain controller), **Private** (a network you trust) and **Public** (anywhere else: cafés, hotels, airports). **Public** is the strictest, and it's what Windows picks for any network it doesn't recognise, including the VirtualBox Host-only network.

Your lab is a trusted network: **Settings → Network & internet → Ethernet → Host-only adapter → Network profile type → Private network**. In PowerShell: `Set-NetConnectionProfile -InterfaceAlias "Host-only" -NetworkCategory Private`.

#### Allow ping

Windows blocks incoming `ping` by default. Enable the built-in rule (as admin):

```powershell
Enable-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)"
```

Or in the GUI: `wf.msc` → **Inbound Rules** → find **File and Printer Sharing (Echo Request - ICMPv4-In)** for the **Private** profile → right-click → **Enable Rule**.

Official reference: [Windows Firewall overview](https://learn.microsoft.com/windows/security/operating-system-security/network-security/windows-firewall/), [`Enable-NetFirewallRule`](https://learn.microsoft.com/powershell/module/netsecurity/enable-netfirewallrule).

### Finding out what's slowing the computer down

#### Task Manager (`Ctrl+Shift+Esc`)

| Tab | Use it to… |
|---|---|
| **Processes** | Click the **CPU**, **Memory**, **Disk** or **Network** column header to sort. The top line is your suspect. Right-click → **End task** to close a frozen program |
| **Performance** | See totals and graphs. **Memory** shows how much is *In use* and *Available*. **CPU** shows *Up time*, which tells you when the computer last restarted |
| **App history** | Which apps used the most resources over time |
| **Startup apps** | What starts at sign-in, and its **Startup impact**. Disabling unnecessary ones is the quickest fix for a slow start |
| **Users** | Who is signed in, and how much each user uses. Sign out a disconnected RDP user here |
| **Details** | Every process with its **PID** and the **user** it runs as. Right-click a column header → *Select columns* to add *Command line* |
| **Services** | Background services and their state. **Open Services** at the bottom for full control |

**Restarting Explorer.** If the taskbar or desktop freezes, find **Windows Explorer** in *Processes* → right-click → **Restart**. Nothing else closes.

#### Resource Monitor (`resmon`)

| Tab | Shows |
|---|---|
| **CPU → Associated Handles** | Type part of a file name in the search box: you see **which process has that file open**. This solves "The action can't be completed because the file is open in another program" |
| **Memory** | Memory per process, and how much is *Hardware Reserved*, *In Use*, *Standby*, *Free* |
| **Disk** | Which files each process reads and writes, and how fast |
| **Network** | Which process talks to which address, and **Listening Ports** with the program behind each |

#### Event Viewer (`eventvwr.msc`)

1. **Windows Logs → System** (or *Application*, or *Security*).
2. On the right: **Filter Current Log…** → *Event level*: tick **Critical**, **Error**, **Warning** → **OK**.
3. Click an event: the **General** tab explains it in words. Note the **Event ID** and **Source**: searching for those two finds the fix in Microsoft's documentation.
4. To find sign-ins: **Security** log → **Filter Current Log…** → *Event IDs*: `4624,4625`. In each event, **Logon Type** says how: **2** at the keyboard, **10** over Remote Desktop, **3** over the network (failed RDP attempts with NLA often appear as type 3).

#### Reliability Monitor (`perfmon /rel`)

A timeline with a stability score from 1 to 10. Red ✖ marks are crashes and failures, blue ⓘ marks are installs and updates. Click a day to see what happened. Perfect for "it started breaking last week": look for an install just before the first red ✖.

---

## Practice

> Before you start, take a snapshot of `lab-win-01`. You'll change accounts and network settings, and a mistake can lock you out.

### Task 1: Know your Windows

1. Find the edition, version and build three ways: `winver`, **Settings → System → About**, and `systeminfo` in Terminal. Do they agree?
2. If it's an evaluation version, run `slmgr /xpr`. Write the expiry date in your lab notes and in your calendar a week earlier.
3. From `systeminfo`, write down: **OS install date**, **System Boot Time**, total physical memory, and the network cards with their IP addresses.
4. Open each of these with `Win+R`: `compmgmt.msc`, `services.msc`, `eventvwr.msc`, `ncpa.cpl`, `sysdm.cpl`. In `compmgmt.msc`, find where users, disks, services and event logs are, all in one window.

### Task 2: Static IP, firewall and ping

1. Find which adapter is the Host-only one, and rename both adapters to `NAT` and `Host-only` ([guide](#find-the-host-only-adapter)).
2. Give the Host-only adapter the static address `192.168.56.20/24`, without a gateway or DNS ([guide](#set-the-static-address)).
3. Check: `ipconfig` shows `192.168.56.20` on *Host-only*, and the internet still works (`curl.exe -I https://www.microsoft.com`). `route print` should show the default route `0.0.0.0` only on the NAT adapter.
4. From `lab-ubu-01`, run `ping -c 3 192.168.56.20`. It fails. Why?
5. Set the Host-only network to **Private**, and enable the ping rule ([guide](#allow-ping)). Ping again from `lab-ubu-01`: now it works.
6. Update your **network diagram** and **password database** with the new address.

### Task 3: Users, groups and UAC

1. Create **`labuser`**, a standard user, with the **Settings app** ([guide](#with-the-settings-app-any-edition)).
2. Create **`labadmin`** and add it to **Administrators**, using **`lusrmgr.msc`** or **PowerShell** ([guide](#managing-local-users-and-groups)). Store both passwords in your password database.
3. Check the result from the command line: `net localgroup Administrators` and `net user labuser`.
4. Sign out, and sign in as `labuser`. Note how long the first sign-in takes: Windows is creating the profile. Find the new folder `C:\Users\labuser`.
5. As `labuser`, try something that needs admin rights: open **Settings → System → Remote Desktop**, or run Terminal as administrator. Which UAC prompt appears? Type the `labadmin` credentials to continue, then cancel.
6. Open two terminals, one normal and one with **Run as administrator** (as `labadmin`). Run `whoami` and `whoami /groups` in both, and compare: which user, which groups, which *Mandatory Level*?

### Task 4: Remote Desktop for a non-admin user

1. Sign in as your **admin** account. Check that Remote Desktop is on, with **Network Level Authentication** ([guide](#setting-up-remote-desktop-properly)).
2. From your **host**, connect as `lab-win-01\labuser`. It fails: what does the message say?
3. On the VM, add `labuser` to **Remote Desktop Users**. Connect again: now it works.
4. While `labuser` is connected over RDP, look at the VirtualBox window of the VM. What happened to the session on the screen?
5. In the RDP session, use the [mstsc options](#connecting-with-remote-desktop-connection-mstsc): turn on the clipboard, then **Save As** `lab-win-01.rdp`. Copy a line of text from your host to the VM and back.
6. Close the RDP window **without signing out**. Sign in on the VM as the admin account, open Task Manager → **Users**: `labuser` is still there, *Disconnected*. Sign them out from here.
7. **Optional, from Linux:** on `lab-ubd-01`, install Remmina (`sudo apt install remmina`) and connect to `192.168.56.20` with the RDP protocol.

### Task 5: Find the troublemaker

1. **A baseline.** Restart the VM, wait two minutes, open Task Manager → **Performance**. Write down CPU %, memory in use, and disk activity when nothing is running. This is what "normal" looks like for this VM.
2. **Make some load.** Open a normal PowerShell window and start a CPU-hungry loop:
   ```powershell
   while ($true) { $null = 1..100000 | ForEach-Object { $_ * 2 } }
   ```
   In Task Manager → **Processes**, sort by **CPU**. Find the culprit, check its **PID** in **Details**, and end it from Task Manager (not from the PowerShell window).
3. **A locked file.** In PowerShell, open a file and keep it locked:
   ```powershell
   $f = [System.IO.File]::Open("C:\Users\Public\locked.txt", 'OpenOrCreate', 'ReadWrite', 'None')
   ```
   Try to delete `C:\Users\Public\locked.txt` in File Explorer: *"The action can't be completed because the file is open…"*. Open `resmon` → **CPU → Associated Handles**, search for `locked.txt`, and find which process holds it. Release it with `$f.Close()`, then delete the file.
4. **Startup.** Task Manager → **Startup apps**: which apps start at sign-in, and which has the highest *Startup impact*?
5. **Sign-in events.** From your host, try to connect over RDP as `labuser` with a **wrong** password, then with the right one. On the VM, as admin: **Event Viewer → Security** → filter Event IDs `4624,4625` ([guide](#event-viewer-eventvwrmsc)). Find both attempts and their *Logon Type*. If you find no 4625 events, check whether failed sign-ins are audited: `auditpol /get /subcategory:Logon`.
6. **History.** Open `perfmon /rel`. Find the day you installed the VM and the first updates.

### Task 6: Where things live

1. In File Explorer: **View → Show → File name extensions** and **Hidden items**. Turn both on: admins always see real file names and hidden folders.
2. In Terminal, show where these point: `echo $env:USERPROFILE`, `$env:APPDATA`, `$env:LOCALAPPDATA`, `$env:TEMP`, `$env:ProgramFiles`. Then open each folder with `explorer $env:APPDATA` and so on.
3. Answer in your lab notes:
   - Where would a program installed "for all users" keep its shared settings?
   - Where does your browser keep its cache?
   - Which folders would you copy to move `labuser`'s files to a new computer?
4. How big is `%TEMP%`? Delete its contents (files in use will be skipped). This is the first thing helpdesk does when a disk is full.

### Done when

- [ ] You can name the edition, version, build and expiry date of `lab-win-01`
- [ ] `lab-win-01` has the static Host-only IP `192.168.56.20`, the **Private** profile, answers `ping` from `lab-ubu-01`, and still reaches the internet
- [ ] `labuser` (standard) and `labadmin` (administrator) exist, and their passwords are in your password database
- [ ] `labuser` connects over RDP with NLA, through *Remote Desktop Users*, without being an administrator
- [ ] You saved a `lab-win-01.rdp` file
- [ ] You found a CPU-hungry process and a locked file with Task Manager and Resource Monitor, and found your own sign-ins in Event Viewer
- [ ] Your baseline numbers, network diagram and password database are updated
- [ ] `lab-win-01` has a `0W1-done` snapshot (take it after everything above works)

---

## Q&A: check yourself

1. A user's laptop runs Windows 11 Home. Name two things a company admin can't do with it.
2. What's the difference between a Windows **edition** and a **version**? How long is a Windows 11 version supported on Pro, and on Enterprise?
3. Which command shows the edition and build in a small window? Which one shows when an evaluation version expires?
4. You need to see users, disks, services and logs on one computer. Which single console opens all of them?
5. What's the difference between a local account, a Microsoft account and a domain account?
6. The built-in Administrator account is disabled. How do you administer Windows, then?
7. Why should daily work happen in a standard account, even for an admin?
8. What's the difference between the UAC **consent** prompt and the **credential** prompt? Who sees which?
9. You renamed the built-in Administrator to `Boss`. Why doesn't that hide it from an attacker?
10. Which group lets a user connect over Remote Desktop without being an administrator?
11. What does Network Level Authentication protect against?
12. A user closes the RDP window instead of signing out. What happens to their programs?
13. Why did `ping` to the Windows VM fail before you changed anything? Name both reasons.
14. Why must the Host-only adapter have no gateway?
15. A user can't delete a file because "it's open in another program", but they've closed everything. How do you find the program?
16. Where's the difference between `%APPDATA%` and `%LOCALAPPDATA%`?
17. Which Event IDs show a successful and a failed sign-in, and in which log?
18. "My computer has been unstable since last week." Which tool shows you what changed, day by day?

## Discussion question

Your manager says: "Users keep calling the helpdesk because they can't install software. Let's just make everyone a local administrator, it'll save us time." What would you answer? What are the risks? What could you offer instead, so users still get the software they need without admin rights?

---

## Extra tasks for self-study

- **winget, Windows' `apt`.** Windows has a package manager: `winget search 7zip`, `winget install 7zip.7zip`, `winget list`, `winget upgrade --all`. Compare it with `apt` from 0L1. Reference: [Use WinGet](https://learn.microsoft.com/windows/package-manager/winget/).
- **Sysinternals.** Microsoft's free power tools for admins. Try [Process Explorer](https://learn.microsoft.com/sysinternals/downloads/process-explorer) (Task Manager on steroids: which DLLs a process loaded, which files it has open) and [Autoruns](https://learn.microsoft.com/sysinternals/downloads/autoruns) (*everything* that starts automatically, far more than Task Manager shows).
- **Password policy.** As admin, run `net accounts` to see the local password policy. Set a minimum length: `net accounts /minpwlen:12`. Then try to give `labuser` a short password. What happens?
- **Lock out a user.** Set `net accounts /lockoutthreshold:5`. Try five wrong passwords for `labuser` over RDP, then check the account in `lusrmgr.msc`. How do you unlock it? Which Event ID records the lockout?
- **Services.** In `services.msc`, find the **Remote Desktop Services** service. Stop it and try to connect. Start it again. What is its **Startup type**, and what do the other options mean?
- **Scheduled task.** In `taskschd.msc`, create a task that writes the date to a file every day (`cmd /c echo %date% %time% >> C:\Users\Public\heartbeat.txt`). Compare it with `cron` (you'll meet `cron` in 1L2).
- **Remote management without RDP.** From a Windows computer, `compmgmt.msc` → right-click *Computer Management (Local)* → **Connect to another computer**. What's needed for that to work? (You'll meet this properly in a domain, lesson 1W1.)

---

## Tips and Tricks (TaT)

### Keyboard shortcuts that save time

| Shortcut | What it does |
|---|---|
| `Win+X` | The admin menu: Terminal (Admin), Device Manager, Disk Management, Event Viewer… |
| `Win+R` | Run: type `services.msc`, `ncpa.cpl`, `\\server\share` or any path |
| `Win+E` / `Win+I` | File Explorer / Settings |
| `Win+L` | Lock the screen. Do it **every time** you leave your desk |
| `Ctrl+Shift+Esc` | Task Manager directly, without the `Ctrl+Alt+Del` screen |
| `Ctrl+Shift+Enter` in Start | Runs what you typed **as administrator** |
| `Win+V` | Clipboard history (turn it on the first time) |
| `Win+Shift+S` | Screenshot of an area. Perfect for tickets |
| `Win+.` | Emoji and special characters |
| `Alt+Enter` on a file | Its Properties |
| `Ctrl+Alt+End` (in RDP) | Ctrl+Alt+Del for the remote computer |

### Useful tricks

| Trick | What it does |
|---|---|
| `Shift`+right-click a program | **Run as different user** |
| Type `cmd` or `powershell` in File Explorer's address bar | Opens a terminal **in that folder** |
| `shell:startup` in `Win+R` | Your Startup folder: shortcuts here run at sign-in |
| `shell:sendto` in `Win+R` | Add your own entries to the right-click → *Send to* menu |
| `msinfo32` → **File → Export** | A full hardware and driver report to attach to a ticket |
| `ipconfig /flushdns` | Clears the DNS cache, when a website "moved" but your computer still goes to the old address |
| `shutdown /r /t 0` | Restarts **now**. Over RDP, Start → Power sometimes only offers *Disconnect* |
| `Get-ComputerInfo` | Everything `systeminfo` shows, as PowerShell objects you can filter |
| Right-click the Start button → **Terminal (Admin)** | The fastest way to an elevated shell |

### Fun facts

- **Why is the main disk called `C:`?** Because `A:` and `B:` were reserved for **floppy disk drives** on the first IBM PCs. Floppies are long gone, but the letters are still kept free.
- **`Ctrl+Alt+Del` was a programmer's shortcut.** David Bradley at IBM invented it in the early 1980s to restart a PC without switching it off, choosing keys you couldn't press by accident. Years later Bill Gates admitted that using it to sign in to Windows was a mistake: Microsoft wanted a single key.
- **Windows NT came from another company's operating system.** Microsoft hired **Dave Cutler**, the architect of the VMS operating system at Digital Equipment Corporation, to build NT. The first version, NT 3.1, came out in 1993. Every Windows since Windows XP, including Windows 11 and Windows Server, is a descendant of NT.
- **Task Manager was a side project.** It was written by Microsoft developer Dave Plummer, who has said he started it at home. It's now the most used admin tool in the world.
- **Solitaire was a training tool.** It came with Windows 3.0 in 1990, partly to teach people used to keyboards how to drag and drop with a mouse.
- **The Blue Screen of Death isn't blue any more.** In 2025 Microsoft replaced it in Windows 11 with a simpler **black** "unexpected restart" screen, after more than 30 years of blue.

### Just for fun

- **God Mode.** Create a new folder on the desktop and rename it to `GodMode.{ED7BA470-8E54-465E-825C-99712043E01C}`. Its icon changes, and inside are **all** Control Panel settings in one list, about 200 of them.
- **Graphics driver panic button.** Press `Win+Ctrl+Shift+B`. The screen goes black for a second and you hear a beep: Windows has just restarted the graphics driver. Useful when the screen freezes or goes black after waking up.
- **Who's using my computer?** On `lab-win-01`, run `query user` while `labuser` is connected over RDP. You'll see both sessions, their states and how long they've been idle. Then send them a message: `msg labuser "Hello from the admin!"`.
- **The oldest command.** `dir`, `copy`, `cd` and `type` work almost the same as in MS-DOS in 1981. Try `ver` in Command Prompt: Windows still answers like DOS did.

### Tip: say it in an interview

Interviewers love candidates with a home lab, but only if they can talk about it. Use your lab as experience: say clearly that it's **your lab**, never pretend it was a production system, and talk about what went wrong and how you fixed it. Problems you solved are worth more than steps you followed.

Use this structure for every answer: **what the task was → what you did → what you learned or would do differently**. Below are typical questions for this lesson, with example answers. Rewrite them in your own words, with your own details: what really happened in *your* lab.

| They ask | You can say |
|---|---|
| "A user can't install a program. What do you do?" | "First I check whether it's allowed software. Users in my lab work as standard users, so installs show a UAC credential prompt and need an admin account. I'd install it with an admin account, or through a package manager like winget, rather than giving the user admin rights." |
| "Why shouldn't users be local admins?" | "Because malware and mistakes run with the rights of the account. In my lab I use a standard account for daily work and a separate admin account, and I've seen the difference in `whoami /groups`: an elevated token has the High Mandatory Level." |
| "How do you give someone Remote Desktop access?" | "Turn Remote Desktop on with Network Level Authentication, and add the user to the Remote Desktop Users group, not to Administrators. I set this up for a standard user in my lab and tested that they couldn't connect before being added to the group. RDP should never be exposed to the internet: from outside, people come in through a VPN." |
| "A computer is slow. Where do you start?" | "Task Manager, sorted by CPU, memory and disk, and compared with a baseline of what's normal for that machine. Then Startup apps. If it's 'slow since last week', Reliability Monitor shows what was installed or crashed that week." |
| "A file can't be deleted because it's open somewhere. What do you do?" | "Resource Monitor, CPU tab, Associated Handles: search for the file name and it shows the process holding it. I reproduced this in my lab with a file locked from PowerShell." |
| "How do you check whether someone tried to sign in to a computer?" | "Event Viewer, Security log, events 4624 for successful and 4625 for failed sign-ins. The Logon Type shows how: 2 at the keyboard, 10 over Remote Desktop." |
| "Tell me about a problem you solved." | Choose a real one: a ping that failed because the network was *Public* and ICMP was blocked, an RDP connection refused because the user wasn't in the right group, or a VM with lost internet after a gateway was set on the wrong adapter. Say how you found the cause, not only how you fixed it. |

> **Show, don't just tell.** Add a short "Windows" section to your lab README: the accounts and groups you created (no passwords), the RDP setup, the firewall rule you enabled, and your baseline numbers.

---

## Troubleshooting

### Accounts and UAC

| Problem | Likely cause and fix |
|---|---|
| `lusrmgr.msc`: *"This snap-in may not be used with this edition of Windows"* | The computer runs **Home**. Use **Settings → Accounts** or `net user`, or upgrade the edition |
| Settings only offers to add a **Microsoft account** | Click **I don't have this person's sign-in information**, then **Add a user without a Microsoft account** |
| A standard user gets a UAC prompt but no admin knows the password | Never remove the **last** working admin account. If it happened, restore the snapshot. On a real computer, recovery needs installation media or the company's management tools |
| `New-LocalUser` is not recognised | You're in 32-bit PowerShell or PowerShell 7 without the module. Use **Windows PowerShell** from the Start menu, or the `net user` commands |
| The new user's first sign-in takes minutes | Normal: Windows is creating the profile and setting up apps. The next sign-in is fast |

### Remote Desktop

| Problem | Likely cause and fix |
|---|---|
| *"To sign in remotely, you need the right to sign in through Remote Desktop Services"* | The user isn't in **Administrators** or **Remote Desktop Users**. Add them to *Remote Desktop Users* |
| *"Your credentials did not work"* | Wrong user name format or password. Use `lab-win-01\labuser` or `.\labuser`. Check the keyboard layout of the password |
| *"Remote Desktop can't connect to the remote computer"* | RDP is off, the VM is off or asleep, wrong IP, or the firewall blocks 3389. Test with `Test-NetConnection 192.168.56.20 -Port 3389` |
| No Remote Desktop option in Settings | The edition is **Home**. Upgrade to Pro, or use another VM |
| *"The remote computer requires Network Level Authentication"* | Your client is very old or NLA can't reach the authentication service. Update the client. Don't turn NLA off as a fix |
| RDP session shows a black screen | Wait 30 seconds, then press `Ctrl+Alt+End` and choose **Sign out**. Reconnect. Updating the VM's graphics (Guest Additions) often helps |
| The person at the VM's screen was kicked out | Normal on Windows 11: one session at a time |

### Network and firewall

| Problem | Likely cause and fix |
|---|---|
| `ping` to Windows times out, but RDP works | ICMP is blocked by default. Enable **File and Printer Sharing (Echo Request - ICMPv4-In)** for the right profile |
| The ping rule is enabled but ping still fails | The rule is enabled for **Private**, but the network is **Public** (or the other way round). Check with `Get-NetConnectionProfile` |
| The Host-only network shows as *Unidentified network* | Normal: it has no gateway. Set its profile to **Private** |
| Internet stopped working after setting the static IP | You set a **gateway** or **DNS** on the Host-only adapter. Remove them: the default route must stay on the NAT adapter (`route print`) |
| *"Windows detected an IP address conflict"* | Another machine uses `192.168.56.20`. Check your diagram, and pick a free address |
| Address `169.254.x.x` on the Host-only adapter | It's set to DHCP but VirtualBox's DHCP is off. Use the static address from Task 2 |

### System

| Problem | Likely cause and fix |
|---|---|
| The evaluation expired: warnings on the desktop, regular automatic shutdowns | Evaluation versions can't be extended indefinitely. Restore a snapshot only for short tests, and plan to reinstall from a fresh evaluation ISO or use a licensed edition |
| Task Manager shows 100% disk all the time | In a VM, often Windows Update or the search indexer right after installation. Wait for updates to finish. If it continues, check *Processes → Disk*, and make sure the VM disk is on an SSD |
| The taskbar or Start menu doesn't respond | Task Manager → **Processes** → **Windows Explorer** → **Restart** |
| Event Viewer's Security log is empty or access denied | You're not running it as an administrator |

---

## Answer key (for mentors)

1. Join it to a domain (or manage it with Group Policy), and connect to it with Remote Desktop. Also: no `lusrmgr.msc`, no Group Policy editor.
2. The edition is the feature set (Home, Pro, Enterprise…), the version is the yearly release (24H2, 25H2). Pro: 24 months. Enterprise and Education: 36 months.
3. `winver`. `slmgr /xpr`.
4. `compmgmt.msc` (Computer Management).
5. A local account exists only on that computer. A Microsoft account is a personal cloud account (Outlook.com and so on) that can sign in to many devices. A domain account lives in Active Directory and works on every computer in the domain.
6. Setup made your own account a member of **Administrators**. Admin work is done with that account, or better, with a separate admin account like `labadmin`.
7. Malware, mistakes and bad links run with the rights of the account. A standard account limits the damage to that user's own files; an admin account can change the whole system.
8. The consent prompt ("Yes/No") is shown to members of Administrators. The credential prompt (asks for an admin's name and password) is shown to standard users.
9. Windows identifies accounts by **SID**, not by name, and the built-in Administrator's SID always ends in **-500**. Attackers and tools can look up the account by its SID.
10. **Remote Desktop Users**.
11. It makes users authenticate **before** a session and sign-in screen are created. That protects against attacks on the sign-in screen and denial of service from anonymous connections.
12. The session is only **disconnected**: programs keep running, and the session uses memory until someone signs it out.
13. The Host-only network was on the **Public** profile, and the **ICMP echo** rule was disabled (Windows blocks incoming ping by default).
14. The Host-only network has no router to the internet. A second default route would send internet traffic into a dead end. The only gateway must be on the NAT adapter.
15. Resource Monitor → **CPU** → **Associated Handles**, search for the file name. (Or Sysinternals Process Explorer → *Find Handle or DLL*.)
16. `%APPDATA%` (Roaming) holds settings that follow the user to other computers in a domain. `%LOCALAPPDATA%` (Local) holds settings and caches that stay on this computer.
17. **4624** successful, **4625** failed, both in the **Security** log.
18. **Reliability Monitor** (`perfmon /rel`).

**Discussion:** local admin rights let any malware or mistake change the whole system, disable security software, and steal credentials from memory to attack other computers. They also make computers drift apart from the standard setup, and make it impossible to know who changed what. Better options: a list of approved software installed by IT, a self-service portal (Company Portal in Intune, Software Center in Configuration Manager), `winget` scripts run by IT, temporary admin rights with approval (Privileged Access Management, or Windows' Administrator protection), and quick turnaround on install requests. Fewer local admins also means fewer helpdesk calls in the long run, because users can't break their systems.
