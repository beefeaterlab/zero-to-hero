# EL1 · When VirtualBox Fails: Diagnose the Hypervisor

> 🚧 **Work in progress.** This lab is a draft under review. Content, commands and tasks may still change.

| | |
|---|---|
| **Type** | Extra lab (optional) · [all extra labs](README.md) |
| **Best time** | As soon as a VM won't start or is strangely slow, or right after [0C1](../0%20-%20Trainee/0C1%20Virtualize%20Everything.md) |
| **Time** | 2–3 hours |
| **You will need** | Your host with VirtualBox, any lab VM, and a snapshot of it |

## The problem

A VM refuses to start with a cryptic `VERR_…` code, runs ten times slower than it should, or shows a little green turtle in its status bar. Most beginners give up on their home lab right here, because the error messages don't say what to do. This lab teaches you to read them, find the cause, and fix it on Windows, macOS and Linux hosts.

### What you will have at the end

- A **diagnosis routine** for VirtualBox problems: where to look, in which order.
- The ability to read **`VBox.log`** and find the line that matters.
- A host checked for the most common conflicts: CPU virtualization off, Hyper-V on Windows, kernel modules on Linux.
- A **VirtualBox troubleshooting page** in your lab documentation, with the fixes that applied to *your* host.

---

## How it works

### Who uses the CPU's virtualization features

VirtualBox needs the CPU's hardware virtualization: **Intel VT-x** or **AMD-V** (called *SVM* in some firmware menus). Only **one** hypervisor can own these features at a time. Problems usually come from one of three things:

| Cause | What happens |
|---|---|
| **Virtualization is switched off in the firmware** (BIOS/UEFI) | VirtualBox can't start 64-bit VMs at all |
| **Another hypervisor already owns it** | On Windows: Hyper-V and features built on it. On Linux: KVM. VirtualBox must share or step back, and becomes slow or fails |
| **VirtualBox's own drivers aren't loaded** | Mostly on Linux hosts after a kernel update, or with Secure Boot |

### The Windows special case: Hyper-V and the green turtle

On Windows, many features quietly start Microsoft's hypervisor at boot: **Hyper-V**, **Virtual Machine Platform** (needed by WSL 2), **Windows Hypervisor Platform**, **Windows Sandbox**, **Docker Desktop**, and **Virtualization-based security**, including **Memory integrity** (*Core isolation*). Many new computers have Memory integrity on by default.

When that hypervisor is running, VirtualBox can't use VT-x directly. It runs **on top of** Hyper-V through an interface called the Windows Hypervisor Platform. VMs still work, but often much slower, some features (like nested virtualization) aren't available, and the VM window shows a **green turtle** icon in its status bar instead of the usual chip icon.

You then have a choice, and **it's a trade-off**, not a simple fix:

| Option | You gain | You lose |
|---|---|---|
| Keep Hyper-V running, accept the turtle | WSL 2, Docker Desktop, Memory integrity all keep working | VirtualBox speed; nested virtualization |
| Turn the Windows hypervisor off | Full VirtualBox speed and features | WSL 2, Docker Desktop, Windows Sandbox stop working; turning off Memory integrity lowers the host's protection against some attacks |
| Use Hyper-V instead of VirtualBox for the lab | Native speed on Windows | The course's VirtualBox instructions don't apply 1:1 |

> **Memory integrity is a security feature.** Turning it off on your own computer is your decision. On a **work** computer, don't change it: ask your IT department, and use their approved virtualization tool.

### Where VirtualBox writes logs

| Log | Where | Contains |
|---|---|---|
| **`VBox.log`** | In each VM's folder, under `Logs/`. The last four runs are kept: `VBox.log`, `VBox.log.1` … `.3` | Everything about one VM run: hardware, which execution engine was used, errors |
| **`VBoxSVC.log`** | Windows: `%USERPROFILE%\.VirtualBox\` · Linux: `~/.config/VirtualBox/` · macOS: `~/Library/VirtualBox/` | The VirtualBox background service: registering VMs, media, networks |
| **`VBoxHardening.log`** | Windows only, in the VM's `Logs/` folder | Why a VM process was blocked from starting (antivirus, DLL injection) |

In the VirtualBox Manager: select the VM → **⋮ (or Machine menu) → Show Log**. From the command line: `VBoxManage showvminfo lab-ubu-01 --log 0`.

---

## Steps

### Step 1: Check the CPU and the firmware

**Windows host:** Task Manager → **Performance → CPU**: *Virtualization: Enabled*. Then run `systeminfo` in a terminal and read the last lines:

- *Hyper-V Requirements: … Virtualization Enabled In Firmware: Yes* → firmware is fine, Hyper-V is **not** running.
- *A hypervisor has been detected. Features required for Hyper-V will not be displayed.* → the Windows hypervisor **is** running (see Step 2).

**Linux host:**

```bash
grep -cE 'vmx|svm' /proc/cpuinfo      # more than 0: the CPU supports it
lscpu | grep -i virtualization         # VT-x or AMD-V
```

If the count is 0 on a modern CPU, virtualization is switched off in the firmware.

**macOS host (Intel):** virtualization is always on. On **Apple silicon** Macs, VirtualBox runs only **ARM** guests: x86 ISOs such as standard Windows 11 or Ubuntu for amd64 won't boot. Use the ARM64 versions.

**Turning it on in the firmware:** restart, enter the setup (often `F2`, `Del`, `F10` or `Esc` right after power-on; on Windows also **Settings → System → Recovery → Advanced startup → Restart now → Troubleshoot → Advanced options → UEFI Firmware Settings**). Look for *Intel Virtualization Technology*, *VT-x*, *SVM Mode* or *AMD-V*, usually under *Advanced*, *CPU Configuration* or *Security*. Enable, save, restart.

### Step 2: Windows only: find out who's using the hypervisor

```powershell
# Is the Windows hypervisor set to start at boot?
bcdedit /enum "{current}" | Select-String hypervisorlaunchtype

# Which optional features use it?
Get-WindowsOptionalFeature -Online | Where-Object { $_.FeatureName -match 'Hyper-V|VirtualMachinePlatform|HypervisorPlatform|Containers-DisposableClientVM' -and $_.State -eq 'Enabled' } | Select-Object FeatureName

# Virtualization-based security and Memory integrity
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard | Select-Object VirtualizationBasedSecurityStatus, SecurityServicesRunning
```

`VirtualizationBasedSecurityStatus` 2 means VBS is running. `SecurityServicesRunning` containing 2 means Memory integrity (HVCI) is on. You can also check **Windows Security → Device security → Core isolation details**.

Start a VM and open its log. Search for `NEM` (Native Execution Manager): lines like `NEM: ... using Hyper-V` confirm VirtualBox runs on top of Hyper-V.

**If you decide to turn the Windows hypervisor off** (all as admin, then restart):

1. Turn off **Memory integrity**: **Windows Security → Device security → Core isolation details → Memory integrity: Off**.
2. Turn off the features you don't need: **Win+R → `optionalfeatures`** → untick *Hyper-V*, *Virtual Machine Platform*, *Windows Hypervisor Platform*, *Windows Sandbox*.
3. Or, keeping the features installed, stop the hypervisor from starting: `bcdedit /set hypervisorlaunchtype off`. To undo: `bcdedit /set hypervisorlaunchtype auto`.
4. Restart, and check `systeminfo` again. The turtle should be gone from your VMs.

Write down exactly what you changed, so you can undo it when you need WSL 2 or Docker again.

### Step 3: Linux only: kernel modules and KVM

VirtualBox on Linux needs its own kernel modules (`vboxdrv` and others). After a kernel update they must be rebuilt.

```bash
lsmod | grep vbox                       # vboxdrv, vboxnetflt, vboxnetadp should be listed
sudo /sbin/vboxconfig                   # rebuild and load them (needs the kernel headers)
sudo apt install linux-headers-$(uname -r)   # Debian/Ubuntu: if vboxconfig complains about headers
```

**Secure Boot.** If Secure Boot is on, the kernel refuses unsigned modules, and `vboxconfig` fails or `modprobe vboxdrv` says *Key was rejected by service*. The fix is to sign the modules with your own key and enroll it (MOK) at the next boot: VirtualBox's installer on Debian and Ubuntu usually walks you through it. Details: [kernel modules and Secure Boot](https://www.virtualbox.org/manual/topics/installation.html#kernel-modules-efi-secure-boot).

**KVM.** If another hypervisor (KVM, used by GNOME Boxes, virt-manager or Android emulators) is loaded, VirtualBox may report `VERR_VMX_IN_USE` or `VERR_SVM_IN_USE`. Check and unload it while you use VirtualBox:

```bash
lsmod | grep kvm
sudo modprobe -r kvm_intel kvm          # Intel   (or: kvm_amd kvm)
```

**USB devices aren't listed in VMs?** Add yourself to the `vboxusers` group: `sudo usermod -aG vboxusers $USER`, then log out and in.

### Step 4: Read a `VBox.log` like an admin

Open the log of any VM that has run at least once, and find these lines (`Ctrl+F` in the log viewer, or `grep` on Linux and macOS):

| Search for | Tells you |
|---|---|
| `VirtualBox VM` (first lines) | VirtualBox version, host OS, date |
| `Host RAM` / `RamSize` | How much memory the host has, and the VM got |
| `HM: HMR3Init` / `VT-x` / `AMD-V` / `NEM` | Which execution engine is used: direct hardware virtualization, or through Hyper-V (NEM) |
| `VERR_` | VirtualBox error codes: the first one is usually the real cause |
| `Guru Meditation` | The VM crashed in a way VirtualBox couldn't handle |
| `Guest Additions` | Whether the guest's Guest Additions version matches the host |

On Linux or macOS:

```bash
grep -nE 'VERR_|Guru Meditation|NEM:|VT-x|AMD-V' ~/"VirtualBox VMs/lab-ubu-01/Logs/VBox.log"
```

Then copy the **exact** error code into a search on the VirtualBox manual or forum. `VERR_` codes are specific; "VirtualBox doesn't work" isn't.

### Step 5: A routine for any VirtualBox problem

1. **Write down the exact error**, with its `VERR_` code, or take a screenshot of the whole dialog (**Details** usually shows more).
2. **One VM or all?** If all VMs fail, it's the host (firmware, hypervisor conflict, drivers, disk space). If one fails, it's that VM's settings or files.
3. **What changed?** A Windows or VirtualBox update, a new kernel, WSL or Docker installed, the VM's folder moved.
4. **Read `VBox.log`** for the first `VERR_` line.
5. **Isolate**: create a new, empty VM with default settings. Does it start? Then the problem is in the old VM's configuration.
6. **Fix, test, document** in your lab notes (ticket, if you've done [0O1](../0%20-%20Trainee/0O1%20How%20IT%20Support%20Works.md)).

---

## Check that it works

- [ ] You know whether your host's VMs run on VT-x/AMD-V directly or through Hyper-V, and you can show the log line that proves it.
- [ ] You found and read at least one `VERR_` line, or confirmed there are none.
- [ ] Your lab notes have a **VirtualBox troubleshooting** page: host OS, CPU, what's enabled, what you changed, and how to undo it.

## Break it on purpose

Pick the exercise for your host. Take a snapshot of the VM first.

1. **All hosts: a missing disk.** Shut down a **test** VM (not one you need), and in its folder rename its `.vdi` file to `.vdi.bak`. Start the VM. Read the error and the VirtualBox Manager's **Media** tool (**File → Tools → Media**). Fix it by renaming the file back. What would you do if the file were really lost? (Answer: restore from backup, [0A1](../0%20-%20Trainee/0A1%20Your%20First%20Script%20and%20Your%20First%20Backup.md).)
2. **All hosts: a locked session.** Start a VM headless (`VBoxManage startvm lab-ubu-01 --type headless`), then try to start it again from the Manager. Read the message, then shut the VM down properly (`VBoxManage controlvm lab-ubu-01 acpipowerbutton`).
3. **Windows host, if you normally run without Hyper-V:** run `bcdedit /set hypervisorlaunchtype auto`, restart, start a VM. Find the turtle and the `NEM` lines in the log. Then set it back to `off` and restart.
4. **Linux host:** `sudo modprobe -r vboxnetadp vboxnetflt vboxdrv` (with all VMs off), then try to start a VM. Read the error, and fix it with `sudo /sbin/vboxconfig` or `sudo modprobe vboxdrv`.

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| **Machine → Show Log**, then **Find** | The fastest way to the log, without searching folders |
| `VBoxManage list hostinfo` | The host as VirtualBox sees it: CPU, cores, memory, virtualization support |
| `VBoxManage showvminfo NAME --machinereadable \| grep -i state` | The VM's real state, even when the GUI is confused |
| `VBoxManage controlvm NAME poweroff` | Pulls the virtual power cable when a VM hangs. Like a real power cut: unsaved data is lost |
| **File → Tools → Media** | Shows every disk VirtualBox knows, which VM uses it, and missing files (marked with a warning) |
| `VBoxBugReport` | Collects logs and system details into one archive, for a forum post or bug report |

### Fun facts

- **"Guru Meditation" comes from the Amiga.** The Commodore Amiga showed a red blinking box with this text when it crashed in the 1980s. VirtualBox kept the name for its most serious VM crashes.
- **The green turtle is official.** It is the icon VirtualBox uses for its slower execution mode through Hyper-V: a turtle, because that is how it feels.
- **VirtualBox wasn't born at Oracle.** It was created by the German company innotek, bought by Sun Microsystems in 2008, and came to Oracle when Oracle bought Sun in 2010.
- **Hardware virtualization is younger than many admins think.** Intel's VT-x arrived in 2005 and AMD-V in 2006. Before that, VirtualBox and VMware used clever software tricks to virtualize the x86 processor, which was never designed for it.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "A VM won't start. How do you approach it?" | "First the exact error and its code, then whether it's one VM or all of them, which tells me host or VM. Then the VM's log for the first error, and what changed recently. On my own lab host, VMs were slow because Hyper-V was running under VirtualBox; I found it in the log and in `systeminfo`, and decided which features I needed." |
| "Why can't two hypervisors run at the same time?" | "They both need the CPU's virtualization extensions, and only one can own them. On Windows, VirtualBox can run on top of Hyper-V through its API, but slower and with fewer features." |

---

## Troubleshooting

| Error or symptom | Likely cause and fix |
|---|---|
| `VT-x is disabled in the BIOS for all CPU modes (VERR_VMX_MSR_ALL_VMX_DISABLED)` or `AMD-V is disabled in the BIOS (VERR_SVM_DISABLED)` | Enable virtualization in the firmware ([Step 1](#step-1-check-the-cpu-and-the-firmware)) |
| Only 32-bit guest types in the *Version* list | Virtualization is off in the firmware, or (on Windows) not available to VirtualBox |
| Green turtle, very slow VMs | The Windows hypervisor is running ([Step 2](#step-2-windows-only-find-out-whos-using-the-hypervisor)) |
| `Kernel driver not installed (rc=-1908)` | Linux host: rebuild the modules with `sudo /sbin/vboxconfig`; check Secure Boot ([Step 3](#step-3-linux-only-kernel-modules-and-kvm)) |
| `VERR_VMX_IN_USE` / `VERR_SVM_IN_USE` | Linux host: KVM is loaded. Unload it, or stop the other hypervisor |
| `The virtual machine … has terminated unexpectedly during startup` | Read `VBox.log` (and on Windows `VBoxHardening.log`): often antivirus or another program injecting into the VM process |
| `Failed to open a session … is already locked by a session` | The VM is already running (maybe headless), or a VirtualBox process hung. `VBoxManage list runningvms`; power it off, or end the leftover `VBoxHeadless`/`VirtualBoxVM` process |
| A VM shows as **inaccessible** | Its folder or `.vbox` file moved or was deleted. Move it back, or remove the entry and **Machine → Add** the `.vbox` file from its new place |
| The VM pauses by itself | The host's disk is full. Free space on the host, then resume the VM |
| Guest Additions features (clipboard, resizing) stopped after a VirtualBox upgrade | Install the matching Guest Additions in the guest (0C1) |
| An Apple silicon Mac can't boot the ISO | x86 ISOs aren't supported there. Use ARM64 versions of the OS |

## Official documentation

- [VirtualBox manual: Troubleshooting](https://www.virtualbox.org/manual/topics/Troubleshooting.html), especially [categorizing and isolating problems](https://www.virtualbox.org/manual/topics/Troubleshooting.html#ts_categorize-isolate) and [collecting debugging information](https://www.virtualbox.org/manual/topics/Troubleshooting.html#collect-debug-info)
- [Host CPU requirements](https://www.virtualbox.org/manual/topics/installation.html#hostcpurequirements) · [Linux host kernel modules](https://www.virtualbox.org/manual/topics/installation.html#externalkernelmodules) · [Kernel modules and Secure Boot](https://www.virtualbox.org/manual/topics/installation.html#kernel-modules-efi-secure-boot) · [The vboxusers group](https://www.virtualbox.org/manual/topics/installation.html#install-linux-vboxusers)
- [Using Hyper-V with VirtualBox](https://www.virtualbox.org/manual/topics/AdvancedTopics.html#hyperv-support)
- Microsoft: [Virtualization-based security](https://learn.microsoft.com/windows/security/hardware-security/virtualization-based-security) · [Memory integrity](https://learn.microsoft.com/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity) · [Core isolation](https://support.microsoft.com/windows/core-isolation-e30ed737-17d8-42f3-a2a9-87521df09b78) · [`bcdedit`](https://learn.microsoft.com/windows-server/administration/windows-commands/bcdedit) · [Enable Hyper-V](https://learn.microsoft.com/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v)
