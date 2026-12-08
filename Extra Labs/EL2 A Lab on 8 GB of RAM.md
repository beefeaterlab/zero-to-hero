# EL2 · A Lab on 8 GB of RAM: Plan Your Resources

> 🚧 **Work in progress.** This lab is a draft under review. Content, commands and tasks may still change.

| | |
|---|---|
| **Type** | Extra lab (optional) · [all extra labs](README.md) |
| **Best time** | Before or during [0C1](../0%20-%20Trainee/0C1%20Virtualize%20Everything.md), if your computer has 8–12 GB of RAM |
| **Time** | 1–2 hours |
| **You will need** | Your host, VirtualBox, the lab VMs (or the plan to create them) |

## The problem

The course runs three VMs at times: an Ubuntu server, an Ubuntu desktop and Windows 11. On a 16 GB computer that's comfortable. On 8 GB, everything crawls: the host swaps, VMs freeze, and it's easy to conclude that "my computer can't do this". Usually it can, with a plan: the right sizes, the right VMs at the right time, and a few tricks.

### What you will have at the end

- A **resource budget** for your host: how much memory, CPU and disk the lab may use.
- **Right-sized VMs**, each with as much as it needs and not more.
- A **"which VMs for which lesson"** plan, so you never run more than you need.
- Measurements before and after, showing the difference.

---

## How it works

### Memory is the real limit

CPU time is shared: if a VM isn't busy, other VMs and the host use the CPU. **Memory isn't shared** the same way: memory you give a running VM is mostly taken from the host, whether the VM uses it or not. When the total is more than the host has, the host starts **swapping** to disk, and everything becomes very slow.

**The budget rule:** host OS + its open programs + all **running** VMs must fit into physical RAM, with a little to spare.

| Item on an 8 GB host | Budget |
|---|---|
| Host OS and VirtualBox | 2.5–3 GB (Windows and macOS need more, a light Linux less) |
| Browser with a few tabs, password manager, notes | 1–1.5 GB |
| **Left for running VMs** | **about 3.5–4 GB** |

That's enough for one Windows VM, **or** two or three Linux servers at once, but not everything together.

### How much each VM really needs

| VM | During installation | For daily lab work | Notes |
|---|---|---|---|
| Ubuntu Server (`lab-ubu-01`) | 2 GB | **1 GB** is enough for the course | No desktop; you work over SSH |
| Ubuntu Desktop (`lab-ubd-01`) | 4 GB | 2–3 GB | The heaviest Linux VM. Often replaceable (see below) |
| Windows 11 (`lab-win-01`) | 4 GB (setup checks it) | 3–4 GB | Below 4 GB it works, but slowly |
| Proxmox (EL7) | 4 GB | 4+ GB | Not realistic on an 8 GB host: plan Level 1 differently |

**vCPUs:** 1 for servers, 2 for desktops and Windows. Never give one VM more vCPUs than your host has **physical cores**, and keep at least one core for the host.

**Disks:** always **dynamically allocated**: a 64 GB virtual disk uses only what's actually written. Put VMs on an **SSD** if you have one: it matters more than CPU.

### The lightest way to follow the course

| Instead of… | Do this | Why |
|---|---|---|
| Ubuntu Desktop as SSH client and workstation | Use your **host** as the client (Windows Terminal, macOS Terminal, or Linux) | Saves 2–3 GB. You only need `lab-ubd-01` as a backup target in 0A1, and an Ubuntu **Server** VM does that job too |
| Running VMs with a window | Start servers **headless** | Saves the host the work of drawing their screens |
| Shutting down and booting again | **Save the machine state** (like hibernation) | Starts in seconds, frees all memory while saved |
| Windows running all day | Start it only for Windows lessons | It's the biggest consumer |

> **If you replace Ubuntu Desktop with a second Ubuntu Server** for 0A1, name it `lab-ubu-03` and give it the IP `192.168.56.11` that `lab-ubd-01` would have had. Write the change in your lab README. The lesson steps work the same; skip the parts that need a desktop.

---

## Steps

### Step 1: Measure your starting point

1. Close everything except what you normally have open while studying (browser, notes).
2. Look at memory use: **Windows**: Task Manager → **Performance → Memory** (*In use*, *Available*). **macOS**: Activity Monitor → **Memory** (*Memory Pressure* graph). **Linux**: `free -h` (*available*).
3. Start the VMs you'd use in a typical lesson, wait two minutes, and look again. Note: total in use, whether the host swaps (Windows: *Committed* much higher than physical; macOS: memory pressure yellow or red; Linux: `free -h` shows swap used growing), and how responsive the host feels.

### Step 2: Write your budget

Fill in this table for **your** host:

| | GB |
|---|---|
| Physical RAM | |
| Host OS + VirtualBox + your usual programs (from Step 1, without VMs) | |
| **Available for running VMs** | |

### Step 3: Right-size the VMs

With each VM **powered off** (not saved):

```bash
VBoxManage modifyvm lab-ubu-01 --memory 1024 --cpus 1
VBoxManage modifyvm lab-ubd-01 --memory 2560 --cpus 2
VBoxManage modifyvm lab-win-01 --memory 4096 --cpus 2
```

Or in the GUI: **Settings → System → Motherboard → Base Memory** and **Processor → Processors**. Also set **Display → Video Memory** to 16 MB for servers.

Inside **Ubuntu Server**, check that the VM is happy with 1 GB after a reboot: `free -h` and `htop`. If *available* stays above 200–300 MB during your tasks, it's fine.

**Lighter Windows** (optional, in `lab-win-01`): **Settings → Accessibility → Visual effects → Animation effects: Off** and **Transparency effects: Off**; **Settings → Apps → Startup**: turn off what you don't need.

### Step 4: Start servers headless, save instead of shutting down

```bash
VBoxManage startvm lab-ubu-01 --type headless       # no window; connect with ssh
VBoxManage controlvm lab-ubu-01 savestate           # pause to disk, frees its RAM
VBoxManage startvm lab-ubu-01 --type headless       # resumes in seconds
```

In the GUI: **Start → Headless Start** (arrow next to *Start*), and **close the window → Save the machine state**.

A saved VM's clock is behind when it resumes. Ubuntu corrects it within a minute; if a command complains about time, wait a little or restart the VM.

### Step 5: Plan which VMs each lesson needs

| Lesson | Must run | Can stay off |
|---|---|---|
| 0C1 | One VM at a time while installing | Everything else |
| 0L1 | `lab-ubu-01`, plus `lab-ubd-01` or the host as client | `lab-win-01` |
| 0L2 | `lab-ubu-01` | Everything else |
| 0W1 | `lab-win-01`; `lab-ubu-01` for one ping test | `lab-ubd-01` |
| 0N1 | One VM at a time is enough | — |
| 0A1 | `lab-ubu-01` and the backup target | `lab-win-01` |
| 0S1 | One VM at a time | — |
| 0O1 | None | All |
| 0X | Mostly one or two at a time; the rebuild needs `lab-ubu-02` and the backup target | `lab-win-01` except for its check |

Put this table in your lab README, with your own changes.

### Step 6: Keep the disk under control

- Delete snapshots you'll never go back to (keep at least the latest per VM). Each snapshot keeps every change since it was taken.
- Keep the VM folder on the fastest disk, and keep at least 15–20% of it free: VirtualBox pauses VMs when the host disk is full.
- Shrinking a disk that grew too big: [EL5](EL5%20Moving%20and%20Resizing%20VMs.md).

---

## Check that it works

- [ ] Your budget table is filled in with measured numbers.
- [ ] The VMs you need for a typical lesson run at the same time without the host swapping, and the host stays responsive.
- [ ] Servers run headless, and you've saved and resumed a VM.
- [ ] Your lab README has the "which VMs for which lesson" table.

## Break it on purpose

1. Give `lab-ubu-01` **512 MB** and boot it. Does it start? Run `sudo apt update && sudo apt upgrade` and watch `htop`. What happens to memory and swap inside the VM? Then set it back to 1 GB.
2. Start **all** VMs with generous memory at once and open a few browser tabs on the host. Watch the host's memory graph and how long it takes to open a program. That's what swapping feels like: now you'll recognise it.

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| `VBoxManage list runningvms` | Which VMs are using memory right now (forgotten headless VMs are common) |
| **Machine → Session Information → Performance Monitor** | CPU and memory of one running VM, live |
| `VBoxManage list hostinfo` | Cores, memory and CPU features of the host as VirtualBox sees them |
| Disable unused VM hardware: audio, USB, a second monitor | Less to emulate; small but free savings |
| On the host, close the browser tabs you don't need | Browsers are often the biggest memory user after the VMs |
| `sudo systemctl set-default multi-user.target` on Ubuntu Desktop | Boots it without the graphical desktop when you only need it as a server. Undo with `graphical.target` |

### Fun facts

- **Early virtualization ran on machines with far less.** IBM's virtual machine system CP-67 in the late 1960s ran several virtual machines on a computer with memory measured in **kilobytes**. Your 8 GB host is millions of times larger.
- **Servers in companies are also "overcommitted".** Hypervisors like Proxmox, VMware and Hyper-V can promise VMs more memory in total than the host has, betting that not all VMs use it at once. It works until it doesn't, which is why admins watch memory closely.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "How do you size a virtual machine?" | "From what it actually needs, measured, not guessed. In my lab I measured each VM with `free` and `htop` during real work and gave servers 1 GB and 1 vCPU. Memory is the real limit on a host, so I budget it: host plus running VMs must fit without swapping." |
| "What happens when a host runs out of memory?" | "It starts swapping, and all VMs slow down together, or the hypervisor has to reclaim memory from VMs. I've seen it on purpose in my lab: everything became unresponsive. The fix is right-sizing and not running more than needed." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| Windows 11 setup refuses to install with less than 4 GB | Setup checks the requirements. Install with 4 GB, lower it afterwards if you must |
| `modifyvm` says the VM is locked | The VM is running or saved. Shut it down fully (or **Discard saved state**), then change it |
| Ubuntu Server is slow with 1 GB | Check what's running (`htop`). During `apt upgrade` or a big task, give it 2 GB temporarily |
| The host is still slow with few VMs running | A forgotten headless VM (`VBoxManage list runningvms`), or the browser. Or the VMs are on a slow hard disk: move them to an SSD |
| A saved VM won't resume after changing settings | Some settings can't change while saved. **Discard saved state** (like pulling the plug), then start normally |
| The time in a resumed VM is wrong | Normal after resuming from a saved state. Ubuntu fixes it within a minute; with Guest Additions installed it's faster |

## Official documentation

- VirtualBox manual: [System settings: memory and processors](https://www.virtualbox.org/manual/topics/working-with-vms.html#settings-motherboard) · [Processor settings](https://www.virtualbox.org/manual/topics/working-with-vms.html#settings-processor) · [Saving the machine state](https://www.virtualbox.org/manual/topics/working-with-vms.html#ct_save-machine-state) · [Headless mode](https://www.virtualbox.org/manual/topics/remotevm.html#headless-mode)
- [`VBoxManage modifyvm`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-modifyvm) · [`VBoxManage controlvm`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-controlvm) · [`VBoxManage startvm`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-startvm)
