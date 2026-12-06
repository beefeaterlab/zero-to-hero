# 0C1 · Virtualize Everything

|                     |                                                                                                               |
| ------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Level**           | 0 · Trainee                                                                                               |
| **Tracks**          | Cloud & Virtualization (main) · Networking · Identity & Access                                                |
| **Target audience** | Complete beginners who have never created a virtual machine                                                   |
| **Prerequisites**   | Basic computer skills, no IT experience. See [Before you start](#before-you-start)                            |
| **Time**            | 6–8 hours (theory 1–2 h, practice 4–6 h)                                                                      |
| **You will need**   | Host with a 64-bit CPU, 8 GB RAM (16 GB recommended), 100 GB free disk space (SSD preferred), internet access |

## Lesson objective

Build the lab you will use for the rest of the course, and learn the tools to work with it.

By the end of this lesson you can:

- explain what virtualization is, what a hypervisor is, and the difference between Type 1 and Type 2;
- install VirtualBox on Windows, macOS or Linux and create Linux and Windows virtual machines;
- choose the right VirtualBox network mode and connect to a VM over **SSH** and **RDP**;
- use snapshots and clones, and explain why a snapshot is not a backup;
- document your lab: a naming scheme, a network diagram and a password database.

### What you will have at the end

Not only knowledge: you finish with a working lab that the next lessons build on.

| Result | Used in |
|---|---|
| VirtualBox installed, hardware virtualization on | Every lesson |
| **Ubuntu Server VM**, updated, reachable over SSH from your host | [0L1 · Linux Basics](0L1%20Linux%20Basics.md) and most Linux lessons |
| **Windows 11 VM** with Guest Additions, reachable over RDP | Windows and Active Directory lessons |
| A `clean-install` snapshot of both VMs | A safe restore point whenever you break something |
| A **Host-only network** (`192.168.56.0/24`) between host and VMs | 0L1 (static IP, SSH keys) |
| A table of what each network mode did on your network | Networking lessons |
| A **lab document**: naming scheme, network diagram, KeePassXC password database | Kept up to date for the whole course |

## Before you start

### You should already be able to

This lesson starts from zero in IT, but not from zero with computers. Before you begin, check that you can:

- **Install and remove programs** on your computer, and you have **administrator rights** on it. A work laptop managed by your company's IT usually won't let you install VirtualBox or change BIOS settings, so use a personal computer.
- **Work with files and folders:** download a file, find it in Downloads, move it, unzip an archive, see how much free disk space you have.
- **Open the system information** of your computer and find how much RAM and which CPU it has.
- **Restart into the BIOS/UEFI setup** (or be ready to look up how for your computer model). You may need it to turn on hardware virtualization.
- **Read technical instructions in English.** Menus, documentation and error messages are in English. You don't need to speak it fluently; a translator for difficult paragraphs is fine.
- **Type commands carefully** and copy-paste them. You don't need to know any commands yet; you need to notice a typo.
- **Search for an error message** and read a forum answer. You will meet errors, and finding the fix is part of the job.

### You don't need

- Any Linux, Windows Server or command-line experience. You start using the terminal in this lesson.
- Networking knowledge. IP addresses and network modes are explained in the theory.
- Programming.

### Quick self-check

If you can answer **yes** to all of these, you're ready:

- [ ] I can install software on this computer, and nobody else's policy blocks me.
- [ ] My computer has a 64-bit CPU, at least 8 GB RAM and 100 GB free disk space (see the table above).
- [ ] I know how much RAM my computer has and where to check it.
- [ ] I can download a 5–6 GB file (the Windows 11 ISO) and find it afterwards.
- [ ] I'm comfortable reading a page of English instructions and following them step by step.

If one of these is a **no**, fix it first: ask a mentor, borrow a better computer, or free up disk space. Everything else you'll learn in this lesson.

## Why VirtualBox?

- **Free and cross-platform:** the same tool and the same steps on Windows, macOS and Linux.
- **Simple:** a clear GUI for beginners, and a command-line tool (`VBoxManage`) for when you want to automate.
- **Safe to break:** a VM is just a few files. If you break it, roll back a snapshot or delete it and start again.

In Level 1 you will move to **Proxmox**, a Type 1 hypervisor used in real server rooms. Everything you learn here (virtual disks, network modes, snapshots, templates) applies there too.

**Supported hosts** (VirtualBox 7.2): Windows, macOS, Linux and Oracle Solaris on x86-64 (Intel/AMD) computers. On ARM64 computers: macOS on Apple silicon, Linux, and Windows 11 (experimental).

> **Apple Silicon Macs (M1 and newer):** VirtualBox runs on them, but only with **ARM64 guests**. Download the ARM64 (aarch64) ISO of Ubuntu. Windows 11 guests are not practical in VirtualBox on these Macs. Use UTM or Parallels for the Windows tasks, or do them on another computer.

---

## Theory

Everything you need for this lesson is in this file. **Theory** explains what virtualization is, which types exist, what each component is called and how virtual networks work. The **[Step-by-step guide](#step-by-step-guide)** after it shows how to create VMs and set up every network mode, and the **Practice** tasks refer to it. Keep the official manual open as a reference.

**Official documentation** (Oracle VirtualBox 7.2 User Manual, don't read it all):

- [About Oracle VirtualBox](https://www.virtualbox.org/manual/topics/Introduction.html#ct_about-virtualbox) and [its features](https://www.virtualbox.org/manual/topics/Introduction.html#features-overview): what VirtualBox can do, in the vendor's words.
- [Virtual Networking](https://www.virtualbox.org/manual/topics/networkingdetails.html): every network mode in detail. The most useful chapter for this lesson.
- [Snapshots](https://www.virtualbox.org/manual/topics/working-with-vms.html#ct_snapshots): what a snapshot saves, and what restoring and deleting do.
- [Creating a New Virtual Machine](https://www.virtualbox.org/manual/topics/create-vm.html#tk_create-vm), [Virtual Machine Settings](https://www.virtualbox.org/manual/topics/working-with-vms.html#ct_settings-window) and the [VBoxManage reference](https://www.virtualbox.org/manual/topics/vboxmanage.html): for the step-by-step guide.

### What virtualization is and why companies use it

**Virtualization** creates virtual versions of servers, storage, networks and other physical machines. Software imitates the hardware, so several virtual machines can run at the same time on one physical computer, each with its own operating system. The guest OS can be different from the host's, and you can change or update a guest without affecting the host.

Why companies use it:

- **Efficient use of hardware.** Fewer physical servers means less space, electricity and cooling in the server room. Resources go back to a shared pool when a VM doesn't need them.
- **Automated management.** A VM can be created from a template in minutes, the same way every time, without manual configuration mistakes.
- **Faster disaster recovery.** A VM is just files. It can be restored or started on another server in minutes instead of hours or days.
- **It's the base of the cloud.** Every cloud server you rent (AWS EC2, Azure VMs) is a VM on the provider's hardware.

### How a hypervisor works

The **hypervisor** is a software layer between the VMs and the hardware (or the host OS). It decides how much CPU, RAM, disk and network each VM gets. When a VM needs to use the hardware, the request goes to the hypervisor first, and the hypervisor passes it on.

- **Type 1** runs directly on the hardware and works like a small operating system itself. It's the most efficient, and it's what servers use. KVM, for example, turns Linux itself into a Type 1 hypervisor. That's what Proxmox is built on.
- **Type 2** runs as a normal application on an existing OS. It's the easy way to run several operating systems on one desktop or laptop.

What the hypervisor does for every VM:

- **Isolation:** each VM is a separate computer with its own OS and apps. VMs share the hardware but don't see each other. If one crashes, the others keep running.
- **Resource allocation:** it shares CPU, RAM, storage and network between the VMs, and you can change the amounts as needs change.
- **Virtual hardware:** the guest sees a virtual CPU, network card and disk controller. The hypervisor either **emulates** real hardware, so any OS works without special drivers, or uses **paravirtualization**: the guest knows it's virtual and uses special, faster drivers (in VirtualBox: the *virtio-net* network card, for example).
- **Management:** creating, starting, monitoring and deleting VMs, from a GUI or from scripts.
- **Migration:** a VM can be moved to another physical server. Type 1 platforms such as Proxmox can do it while the VM keeps running (**live migration**).

### Key terms

| Term | Meaning |
|---|---|
| **Host** | The physical computer that runs the hypervisor |
| **Guest** | The operating system running inside a VM |
| **Hypervisor** | Software that creates and runs VMs and shares the host's CPU, RAM, disk and network between them |
| **Type 1 (bare-metal)** | Runs directly on the hardware: Proxmox (KVM), VMware ESXi, Hyper-V, Xen. Used on servers |
| **Type 2 (hosted)** | Runs as an application on top of a normal OS: VirtualBox, VMware Workstation, Parallels. Used on desktops and laptops |
| **VT-x / AMD-V** | CPU features that make virtualization fast. They must be enabled in the BIOS/UEFI |
| **Virtual disk** | A file that the guest sees as a hard drive (`.vdi`, `.vmdk`, `.vhd`) |
| **Dynamically allocated disk** | Starts small and grows as the guest writes data. Saves space |
| **Fixed-size disk** | Takes all its space at creation. A bit faster and never grows unexpectedly |
| **ISO image** | A file copy of an installation DVD. You "insert" it into the VM's virtual DVD drive |
| **Snapshot** | The saved state of a VM at a moment in time, so you can roll back to it |
| **Clone** | A copy of a VM. **Full clone** = independent copy. **Linked clone** = shares the parent's disk, saves space, but needs the parent |
| **Template** | A clean, prepared VM you clone instead of installing from scratch every time |
| **Guest Additions** | Drivers and tools installed inside the guest: better video and screen resizing, shared clipboard, shared folders, time sync |
| **OVA / OVF** | A standard format for exporting a VM to a single file and importing it into another hypervisor |

### Types of virtualization

| Type | What it does | Examples |
|---|---|---|
| **Server** | Splits one physical server into many virtual servers. This is what you do in this lesson | VirtualBox, Proxmox, VMware ESXi, Hyper-V |
| **Desktop** | Runs desktop operating systems in VMs. **VDI:** every user gets their own VM on a remote server. **Local:** a hypervisor on your own computer runs a VM with another OS (this lesson). **Session-based:** many users share one server and connect to sessions on it, not to their own VMs | VDI: VMware Horizon, Amazon WorkSpaces. Session-based: Microsoft RDS (formerly Terminal Services), Citrix |
| **Storage** | Combines physical storage, even from different vendors, into one pool, and gives out **virtual volumes** (LUNs, virtual disks) from it. **Host-based:** software on the server does it. **Array-based:** the storage array does it. **Network-based:** a device in the storage network does it | Host-based: LVM, ZFS, Storage Spaces. Array-based: a storage array's own volumes. Network-based: SAN and NAS virtualization appliances. RAID also presents many disks as one |
| **Network** | Runs several isolated virtual networks on the same physical equipment, each with its own addresses, routing and security rules. **SDN** (software-defined networking) moves network control into central software. **NFV** (network function virtualization) runs firewalls, routers or load balancers as software. **Overlay networks** build virtual networks on top of an existing one | VLANs, VXLAN, virtual switches, OPNsense in a VM |
| **Application** | Separates an application from the OS, so apps don't conflict and old apps run on new systems. It can run on a server (the user only sees the window), be isolated on the user's computer, or be streamed in parts as needed | Microsoft App-V, RemoteApp, containers (Docker) |
| **Data** | A software layer between many data sources and the applications that use them, so apps don't need to know where the data lives | Data virtualization platforms (Level 2+) |

### Virtualization vs cloud vs containers

- **Cloud computing** is renting computing resources over the internet and paying only for what you use. Virtualization makes it possible: the provider runs VMs on its hardware, and you manage them through a web console or an API.
- **Containers** (Docker) are a kind of application virtualization. A container packs an application with its libraries, settings and dependencies, and runs on any Linux host or VM. A container doesn't include a full OS, so it is much lighter and starts in seconds. You'll meet containers in later levels.

### How virtual networks work

A VM has a **virtual network card** (NIC). The guest OS sees it as real hardware and installs a driver for it. Where the "cable" from that card goes is decided by the hypervisor, and that's what the **network mode** sets.

Every hypervisor offers the same basic building blocks, under different names:

| Building block | What it does | Can the VM reach the internet? | Can others reach the VM? |
|---|---|---|---|
| **NAT** | The hypervisor acts as a small home router for the VM. The VM is hidden behind the host's IP address | Yes | Only through **port forwarding** |
| **Bridged** | The VM's card is connected to the same physical network as the host, like a second computer plugged into the same switch | Yes, through your real router | Yes, it has its own address in your LAN |
| **Host-only** | A private network between the host and its VMs. The host gets a virtual network card in it | No | Yes, from the host and other VMs on it |
| **Internal / private** | A network only between VMs. The host isn't part of it | No (unless one VM routes) | Only from VMs on the same network |
| **Not attached / disconnected** | A card with no cable | No | No |

Two ideas help everything else make sense:

- **A virtual switch.** Every network mode except NAT connects VMs to a virtual switch inside the hypervisor. VMs on the same virtual switch see each other, like computers on one office switch.
- **DHCP.** In NAT, NAT Network and Host-only modes, VirtualBox runs a small DHCP server that hands out IP addresses. In Bridged mode, your real router does it. In Internal mode, nobody does: you set static IPs or run your own DHCP server in a VM.

### Network modes in other hypervisors

You'll meet the same ideas in every hypervisor of this course. Knowing the mapping saves time when you switch tools:

| Idea | VirtualBox | VMware Workstation | Hyper-V | Proxmox (Level 1) |
|---|---|---|---|---|
| Behind the host's IP, internet only | NAT / NAT Network | NAT (`VMnet8`) | *Default Switch* | NAT with masquerading on a bridge (manual setup) |
| Directly on the physical LAN | Bridged | Bridged (`VMnet0`) | **External** virtual switch | Linux bridge `vmbr0` (the default) |
| Host and VMs only | Host-only | Host-only (`VMnet1`) | **Internal** virtual switch | A bridge with no physical port, with an IP on the host |
| VMs only | Internal network | LAN segment | **Private** virtual switch | A bridge with no physical port and no host IP |
| Separate networks on one cable | (not in the GUI) | (not in the GUI) | VLAN ID on the adapter | VLAN tags on a VLAN-aware bridge (Level 2) |

### VirtualBox network modes

This is the most important part of the lesson. Most "I can't connect to my VM" problems come from the network mode. This section is the overview. How to set up each mode is in the guide: [Configuring virtual networks](#configuring-virtual-networks).

This table follows the official overview in the VirtualBox manual:

| Mode | VM → Host | Host → VM | VM ↔ VM | VM → LAN / internet | LAN → VM | Typical use |
|---|---|---|---|---|---|---|
| **NAT** (default) | ✅ | Port forwarding | ❌ | ✅ | Port forwarding | One VM that only needs internet |
| **NAT Network** | ✅ | Port forwarding | ✅ | ✅ | Port forwarding | Several VMs that talk to each other and need internet |
| **Bridged** | ✅ | ✅ | ✅ | ✅ | ✅ | The VM acts like a real device in your home network |
| **Host-only** | ✅ | ✅ | ✅ | ❌ | ❌ | A private lab network between the host and the VMs |
| **Internal** | ❌ | ❌ | ✅ | ❌ | ❌ | Fully isolated networks (for example, behind a virtual router in Level 1) |

There are also **Not attached** (a network card with no cable plugged in), **Cloud** and **Generic** modes. You won't need them in this course.

> **The lab setup for this course:** **Adapter 1 = NAT** (internet) + **Adapter 2 = Host-only** (a stable address for SSH and RDP from the host). It works on any network, even when you take your laptop somewhere else.

### Which mode should I use?

Answer the questions in order. The first "yes" gives you the mode:

1. Must the VM be completely isolated, with only other VMs around it? → **Internal network**
2. Must other devices in your LAN (phone, other computers) reach the VM directly? → **Bridged**
3. Must several VMs talk to each other **and** reach the internet, with the host using forwarded ports? → **NAT Network**
4. Must you reach the VM from the host with a fixed address, and does it also need internet? → **NAT + Host-only** (two adapters, the course default)
5. Does it only need internet? → **NAT**

You can combine modes: up to four adapters in the GUI, each in a different mode. Most real labs use two or three.

### Snapshots

A snapshot saves:

- **all VM settings**, including the virtual hardware. Restoring also undoes changes to RAM, CPU or disks you made later;
- **the state of the virtual disks.** From the moment of the snapshot, VirtualBox writes all changes to a new **differencing image**, and the original disk is no longer changed;
- **the memory**, if the VM was running. After a restore, the VM continues from the exact moment, with the same programs open. This file can be as large as the VM's RAM.

| Action | What happens |
|---|---|
| **Take** | Saves the current state. A running VM pauses for a moment and continues |
| **Restore** | Returns the VM to the snapshot. **Everything since then is lost**, including files you created. Take a new snapshot first if you may want to come back |
| **Delete** | Doesn't change the VM. It merges the differencing image back and frees the disk space. It can take a while and needs free space |

**Snapshots are not backups.** A snapshot lives on the same disk as the VM and depends on the VM's base disk. If the disk dies or a file gets corrupted, the snapshots are lost with it. Snapshots also grow as the VM writes data, and long chains make the VM slower. Use them as a short-term "undo" before a risky change, then delete them. A **backup** is a separate copy, stored somewhere else (see the 3-2-1 rule in the Monitoring & Backup track). Also note: exporting a VM to OVA doesn't include its snapshots, only the current state.

### Licensing: the Extension Pack

The VirtualBox base package is free (GPL). The **Oracle VM VirtualBox Extension Pack** adds extras such as the built-in remote display (VRDP) and webcam passthrough, but it has a different license (PUEL): free for personal and educational use, **paid for commercial use**. Oracle does audit companies for this. For this course you don't need the Extension Pack. Never install it on a work computer without checking with your company.

---

## Step-by-step guide

Use this guide during the practice, and come back to it whenever you create a new VM or change a network. It is written for Oracle VirtualBox 7.x: menu names can differ slightly between versions, but the settings are the same.

### Creating a virtual machine

#### Before you create a VM

Have these ready:

- **The installation image (ISO)** of the operating system, downloaded from the vendor's official site: [Ubuntu](https://ubuntu.com/download/server), [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/) for Windows and Windows Server.
- **A name** from your naming scheme (Task 5), for example `lab-ubu-01`. The name becomes the folder and file names on disk, so avoid spaces and special characters.
- **Free disk space** on the drive that holds your VMs. Check **File → Preferences → General → Default Machine Folder** and move it to a big drive **before** you create VMs.
- **Hardware virtualization enabled** (VT-x / AMD-V, Task 1). Without it, 64-bit guests don't start.
- **Expert mode** on (**File → Preferences**, experience level), so the wizard shows every option described below.

#### How much CPU, RAM and disk to give

A VM uses real resources of your host while it runs. Two rules:

1. **Leave the host enough:** at least **4 GB RAM** and **2 CPU threads** for your own operating system, more if you run a browser with many tabs.
2. **Don't give one VM more than half** of the host's CPU threads or RAM. More vCPUs than needed can even make a VM slower.

Starting points for this course:

| Guest | vCPU | RAM | Disk | Notes |
|---|---|---|---|---|
| Ubuntu Server | 1–2 | 2 GB | 25 GB | No desktop, so it needs very little |
| Ubuntu Desktop | 2 | 4 GB | 30 GB | The desktop needs RAM and video memory |
| Windows 11 | 2–4 | 4–8 GB | 64 GB | Requires 2 vCPU, 4 GB, 64 GB, TPM 2.0 and Secure Boot |
| Windows Server 2022/2025 | 2 | 4 GB | 50 GB | 2 GB works for Server Core (no desktop) |
| Router / firewall (OpenWRT, OPNsense) | 1 | 256 MB–1 GB | 1–16 GB | Level 1 |

You can change CPU and RAM later with the VM powered off. Growing a disk later is possible but needs extra steps inside the guest, so give the disk enough space from the start. A **dynamically allocated** disk only uses the space the guest has actually written, so a generous size costs nothing up front.

#### The New VM wizard

Click **New** (or **Machine → New**). In Expert mode all options are on one page, in three sections. Official description of every field: [Creating a New Virtual Machine](https://www.virtualbox.org/manual/topics/create-vm.html#tk_create-vm).

#### Name and operating system

| Field | What to enter |
|---|---|
| **Name** | `lab-ubu-01` (your naming scheme) |
| **Folder** | Where the VM's files are stored. Default: the *Default Machine Folder* |
| **ISO Image** | The installation ISO. VirtualBox reads it and usually fills in Type and Version for you |
| **Type / Subtype / Version** | *Linux / Ubuntu (64-bit)*, *Microsoft Windows / Windows 11 (64-bit)*, and so on. This sets sensible defaults (chipset, firmware, TPM, disk controller), so choose correctly. If only 32-bit versions are listed, hardware virtualization is off |
| **Skip Unattended Installation** | **Tick it** in this course. Unattended installation types the answers for you, but you need to know the installer screens. Use it later when you just need a quick VM ([details](https://www.virtualbox.org/manual/topics/create-vm.html#tk_create-vm-unattended-install)) |

#### Hardware

| Field | What to choose |
|---|---|
| **Base Memory** | RAM from [the sizing table](#how-much-cpu-ram-and-disk-to-give). Stay in the green part of the slider |
| **Processors** | vCPUs from [the sizing table](#how-much-cpu-ram-and-disk-to-give) |
| **Enable EFI** | Modern firmware instead of the old BIOS. **Required** for Windows 11 (VirtualBox ticks it automatically for that type). Optional for Linux |

For Windows 11, VirtualBox also adds a virtual **TPM 2.0** and turns on **Secure Boot** automatically. You can check them later in **Settings → System**.

#### Hard disk

| Option | What it means |
|---|---|
| **Create a Virtual Hard Disk Now** | The normal choice for a new VM |
| **Use an Existing Virtual Hard Disk File** | Attach a disk you already have, for example a downloaded appliance or a disk from another VM |
| **Do Not Add a Virtual Hard Disk** | For live ISOs or VMs that boot from the network |
| **Size** | From [the sizing table](#how-much-cpu-ram-and-disk-to-give) |
| **Pre-allocate Full Size** | Unticked = **dynamically allocated** (grows as needed, saves space, the course default). Ticked = **fixed size** (takes all space now, slightly faster, never surprises you by growing) |
| **Hard Disk File Type** | **VDI**: VirtualBox's own format, use it by default. **VMDK**: VMware's format, choose it if you plan to move the VM to VMware. **VHD**: Microsoft's older format (Hyper-V, Virtual PC) |

Click **Finish**. The VM appears in the list, powered off. Nothing is installed yet: you've only built an empty computer with a DVD (the ISO) in its drive.

#### VM settings worth checking after creation

Select the VM → **Settings**. Change these only while the VM is **powered off**. The manual describes each page: [Virtual Machine Settings](https://www.virtualbox.org/manual/topics/working-with-vms.html#ct_settings-window).

| Page | Setting | Recommendation |
|---|---|---|
| **General → Advanced** | Shared Clipboard, Drag'n'Drop | *Bidirectional* for desktop VMs (needs Guest Additions). *Disabled* for servers |
| **General → Description** | Free text | Write the VM's purpose, IP address and owner. You'll thank yourself later |
| **System → Motherboard** | Boot Order | Optical first, then Hard Disk, is fine. Untick **Floppy** |
| **System → Motherboard** | Chipset | Leave the default (PIIX3 or ICH9) unless a guide tells you otherwise |
| **System → Processor** | Enable Nested VT-x/AMD-V | Only for VMs that will run their own VMs (GNS3, Proxmox in a VM) |
| **System → Acceleration** | Paravirtualization Interface | *Default*: KVM for Linux guests, Hyper-V for Windows. Gives better timekeeping and performance ([details](https://www.virtualbox.org/manual/topics/working-with-vms.html#gimproviders)) |
| **Display → Screen** | Video Memory, Graphics Controller | 128 MB for desktops, 16 MB is enough for servers. Keep the controller VirtualBox chose: *VMSVGA* for Linux, *VBoxSVGA* for Windows |
| **Storage** | Controller and disks | Here you see the disk and the optical drive with the ISO. After installation, click the drive → **Remove Disk from Virtual Drive** |
| **Audio** | Enable Audio | Turn it off for servers |
| **Network** | Adapters 1–4 | See [Configuring virtual networks](#configuring-virtual-networks) |
| **USB** | USB controller | USB 1.1 works without extras. USB 2.0/3.0 passthrough needs the Extension Pack (see [Licensing](#licensing-the-extension-pack)) |
| **Shared Folders** | Folders shared with the host | Handy for desktops (needs Guest Additions). For servers, prefer `scp` (0L1) |

#### Installing the guest OS

1. Select the VM and click **Start**. It boots from the ISO.
2. Click inside the window to give the VM your keyboard and mouse. To get them back, press the **Host key** (Right Ctrl on Windows and Linux, Left ⌘ on macOS).
3. Go through the installer. For Ubuntu Server, see the installer table in Task 2. For Windows, the important choices are the edition (**Pro**, **Enterprise** or **Education**: Home can't accept RDP) and a **local account**.
4. When the installer finishes and reboots, check that the ISO is ejected (**Devices → Optical Drives**). Otherwise the VM may boot into the installer again.
5. Log in, install updates, and take a snapshot called `clean-install`.

#### Guest Additions

**Guest Additions** are drivers and tools that run inside the guest. They give you automatic screen resizing, a shared clipboard, drag and drop, shared folders, time synchronisation and better graphics performance. Official description: [Guest Additions](https://www.virtualbox.org/manual/topics/guestadditions.html#guestadd-intro).

| Guest | How to install |
|---|---|
| **Windows** | **Devices → Insert Guest Additions CD image**, open the virtual DVD in Explorer, run `VBoxWindowsAdditions.exe`, accept the drivers, reboot |
| **Ubuntu Desktop** | Install the build tools first: `sudo apt install -y build-essential dkms linux-headers-$(uname -r)`. Then **Devices → Insert Guest Additions CD image**, and run `sudo sh /media/$USER/VBox_GAs_*/VBoxLinuxAdditions.run`. Reboot |
| **Ubuntu Server** | Usually not needed: you work over SSH, not in the VM window |

After a VirtualBox upgrade, update the Guest Additions in your VMs the same way, so the versions match. Details: [Installing Guest Additions](https://www.virtualbox.org/manual/topics/guestadditions.html#guestadd-install).

#### Creating a VM from the command line

Everything in the wizard can be done with `VBoxManage`. This creates the same Ubuntu Server VM as the steps above. Run it on the host (on Windows, `VBoxManage.exe` is in `C:\Program Files\Oracle\VirtualBox\`):

```bash
VM=lab-ubu-02
ISO=~/Downloads/ubuntu-24.04-live-server-amd64.iso     # your ISO path

VBoxManage createvm --name "$VM" --ostype Ubuntu_64 --register
VBoxManage modifyvm "$VM" --cpus 2 --memory 2048 --vram 16 --audio-enabled off
VBoxManage modifyvm "$VM" --nic1 nat --nic2 hostonly --host-only-adapter2 vboxnet0

DISK="$(VBoxManage list systemproperties | sed -n 's/^Default machine folder: *//p')/$VM/$VM.vdi"
VBoxManage createmedium disk --filename "$DISK" --size 25600            # MB, dynamically allocated
VBoxManage storagectl "$VM" --name SATA --add sata --controller IntelAhci
VBoxManage storageattach "$VM" --storagectl SATA --port 0 --device 0 --type hdd --medium "$DISK"
VBoxManage storageattach "$VM" --storagectl SATA --port 1 --device 0 --type dvddrive --medium "$ISO"

VBoxManage startvm "$VM"
```

`VBoxManage list ostypes` shows every valid `--ostype`. On Windows hosts the Host-only adapter has a long name such as *VirtualBox Host-Only Ethernet Adapter*: find it with `VBoxManage list hostonlyifs`.

Reference: [createvm](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-createvm), [modifyvm](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-modifyvm), [createmedium](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-createmedium), [storagectl](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-storagectl), [storageattach](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-storageattach).

### Configuring virtual networks

The overview of all modes is in [VirtualBox network modes](#virtualbox-network-modes). Here is how to set up and use each one.

#### The network adapter settings

**Settings → Network** shows four tabs, **Adapter 1** to **Adapter 4**. Each is one virtual network card. A VM can have up to **eight**; the last four can only be configured with `VBoxManage modifyvm`. Official reference: [Virtual Networking Hardware](https://www.virtualbox.org/manual/topics/networkingdetails.html#nichardware).

| Setting | Meaning |
|---|---|
| **Enable Network Adapter** | Adds the card to the VM. Changing it needs the VM powered off |
| **Attached to** | The network mode (see below). Can be changed while the VM runs |
| **Name** | Which network: the physical card for Bridged, `vboxnet0` for Host-only, the network name for Internal and NAT Network |
| **Adapter Type** (Advanced) | The emulated hardware. **Intel PRO/1000 MT Desktop** is the default and works everywhere. **Paravirtualized Network (virtio-net)** is faster for Linux guests. **PCnet** types are for very old guests |
| **Promiscuous Mode** (Advanced) | Whether the card may see traffic meant for other machines. *Deny* is normal. *Allow VMs* or *Allow All* is needed later for virtual routers, firewalls and packet capture labs |
| **MAC Address** (Advanced) | The card's hardware address. Click the refresh button to generate a new one, for example after cloning |
| **Cable Connected** (Advanced) | Unticking it "unplugs the cable" while the VM runs. A quick way to test how a server behaves without network |
| **Port Forwarding** (NAT only) | Rules that open a host port into the VM |

> **Inside the guest**, the adapters appear in order. In an Ubuntu VM in VirtualBox, Adapter 1 is usually `enp0s3` and Adapter 2 is `enp0s8`. In Windows they are *Ethernet*, *Ethernet 2*, and so on. Match them by **MAC address**: `ip link` in Linux, `ipconfig /all` in Windows.

#### NAT

**When:** one VM that needs internet, and you connect to it through forwarded ports. The default for new VMs. [Official description](https://www.virtualbox.org/manual/topics/networkingdetails.html#network_nat)

**What the VM gets:** IP `10.0.2.15/24`, gateway `10.0.2.2`, DNS `10.0.2.3`. Every VM gets the **same** address, because each VM has its own private NAT. That's why two NAT VMs can't see each other. A second NAT adapter in the same VM uses `10.0.3.0/24`, and so on. From inside the VM, `10.0.2.2` also reaches services running on the host.

**Set up:** **Settings → Network → Adapter 1 → Attached to: NAT**. Nothing else is needed for internet access.

**Port forwarding** (to reach the VM from the host): **Adapter 1 → Advanced → Port Forwarding → +**

| Name | Protocol | Host IP | Host Port | Guest IP | Guest Port |
|---|---|---|---|---|---|
| ssh | TCP | 127.0.0.1 | 2222 | (empty) | 22 |
| rdp | TCP | 127.0.0.1 | 3390 | (empty) | 3389 |
| web | TCP | 127.0.0.1 | 8080 | (empty) | 80 |

- **Host IP `127.0.0.1`** means only your own computer can use the forwarded port. Leaving it empty opens the port to your whole LAN.
- **Guest IP** can stay empty: VirtualBox sends the traffic to the VM's NAT address.
- Use host ports above 1024 (Linux and macOS hosts can't use lower ones without root).

Then connect to `127.0.0.1` and the **host** port: `ssh -p 2222 user@127.0.0.1`, `mstsc /v:127.0.0.1:3390`, `http://127.0.0.1:8080`. Details: [Configuring Port Forwarding with NAT](https://www.virtualbox.org/manual/topics/networkingdetails.html#natforward).

Command line:

```bash
# VM powered off:
VBoxManage modifyvm lab-ubu-01 --nic1 nat --nat-pf1 "ssh,tcp,127.0.0.1,2222,,22"
# VM running:
VBoxManage controlvm lab-ubu-01 natpf1 "web,tcp,127.0.0.1,8080,,80"
# Remove a rule:
VBoxManage controlvm lab-ubu-01 natpf1 delete web
```

**Limits to remember:** `ping` from the VM may fail even when the internet works (check with `curl -I https://ubuntu.com`). Protocols other than TCP and UDP don't pass, so old PPTP VPNs fail. See [NAT Limitations](https://www.virtualbox.org/manual/topics/networkingdetails.html#nat-limitations).

#### NAT Network

**When:** several VMs that must talk to each other **and** reach the internet, but stay hidden from your LAN. Like a home router shared by your VMs. [Official description](https://www.virtualbox.org/manual/topics/networkingdetails.html#network_nat_service)

**Create the network once:** **File → Tools → Network Manager → NAT Networks → Create**.

| Field | Example |
|---|---|
| Name | `lab-nat` |
| IPv4 Prefix | `10.0.10.0/24` |
| Enable DHCP | ✅ |

VirtualBox's router in this network is `.1` (here `10.0.10.1`), and its DHCP server gives the VMs addresses automatically.

**Connect VMs:** **Settings → Network → Adapter 1 → Attached to: NAT Network → Name: `lab-nat`**. Do it for each VM.

**Port forwarding** is set on the **network**, not on the VM, so you must enter the VM's IP: **Network Manager → NAT Networks → `lab-nat` → Port Forwarding** → *ssh, TCP, 127.0.0.1, 2201, 10.0.10.5, 22*. Give such VMs a DHCP-independent static IP (0L1, Task 4) so the rule keeps working.

Command line:

```bash
VBoxManage natnetwork add --netname lab-nat --network "10.0.10.0/24" --enable --dhcp on
VBoxManage natnetwork modify --netname lab-nat --port-forward-4 "ssh-ubu01:tcp:[127.0.0.1]:2201:[10.0.10.5]:22"
VBoxManage modifyvm lab-ubu-01 --nic1 natnetwork --nat-network1 lab-nat
VBoxManage natnetwork list
```

Reference: [VBoxManage natnetwork](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-natnetwork).

#### Bridged

**When:** the VM must look like a real device on your home network: other computers, your phone or a printer must reach it directly. [Official description](https://www.virtualbox.org/manual/topics/networkingdetails.html#network_bridged)

**Set up:** **Adapter → Attached to: Bridged Adapter → Name:** the physical card your host uses to reach the network (for example *Intel Ethernet*, `enp3s0`, `wlp2s0` or *Wi-Fi*). If you choose the wrong card, the VM gets no address.

**What the VM gets:** an address from **your router's** DHCP, in the same subnet as your host, for example `192.168.1.57`. Connect to it directly: `ssh user@192.168.1.57`.

Things to know:

- **Wi-Fi:** most wireless cards can't really bridge, so VirtualBox rewrites the VM's MAC address. It usually works at home, but some routers, and most office, hotel and university networks, block it or give the VM no address.
- **Your network, your rules:** the VM is now visible to everybody on the LAN. Keep it updated and protected like a real computer. Never bridge lab DHCP servers or routers: they'll confuse your whole home network.
- **The address changes** when you move to another network. That's why the course lab uses NAT + Host-only instead.

Command line: `VBoxManage modifyvm lab-ubu-01 --nic1 bridged --bridge-adapter1 enp3s0` (list the names with `VBoxManage list bridgedifs`).

#### Host-only

**When:** a stable private network between your host and your VMs, for SSH, RDP and lab traffic, that works the same wherever your laptop is. [Official description](https://www.virtualbox.org/manual/topics/networkingdetails.html#network_hostonly)

**Check or create the network:** **File → Tools → Network Manager → Host-only Networks**.

| Field | Default |
|---|---|
| Name | `vboxnet0` (Linux, macOS) or *VirtualBox Host-Only Ethernet Adapter* (Windows) |
| IPv4 Address (the host) | `192.168.56.1/24` |
| DHCP Server | On, addresses from `192.168.56.101` |

If the list is empty, click **Create**. You can turn DHCP off and use only static addresses.

**Connect VMs:** **Adapter 2 → Attached to: Host-only Adapter → Name: `vboxnet0`**.

**What the VM gets:** an address like `192.168.56.101` (DHCP) or the static address you set, for example `192.168.56.10` (0L1, Task 4). Your host reaches it at that address; it reaches the host at `192.168.56.1`.

Things to know:

- **No gateway, no internet** on this network. Combine it with a NAT adapter for internet ([recipe A](#recipe-a--the-course-lab-use-this-by-default)).
- **Linux and macOS hosts** only allow `192.168.56.0/21` by default. To use other ranges, list them in `/etc/vbox/networks.conf`, for example `* 10.0.0.0/8 192.168.0.0/16`.
- **macOS hosts** (VirtualBox 7) use *host-only networks* defined by an address range instead of `vboxnet` cards. The idea is the same: create one in Network Manager and pick it by name.

Command line:

```bash
VBoxManage hostonlyif create                                   # creates vboxnet0 (or the next free number)
VBoxManage hostonlyif ipconfig vboxnet0 --ip 192.168.56.1 --netmask 255.255.255.0
VBoxManage list hostonlyifs
VBoxManage modifyvm lab-ubu-01 --nic2 hostonly --host-only-adapter2 vboxnet0
```

Reference: [VBoxManage hostonlyif](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-hostonlyif), [VBoxManage hostonlynet](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-hostonlynet) (macOS hosts), [VBoxManage dhcpserver](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-dhcpserver).

#### Internal network

**When:** a fully isolated network between VMs: a lab "office LAN" behind a virtual router, a malware lab, or a test of a DHCP server that must not leak into your home network. [Official description](https://www.virtualbox.org/manual/topics/networkingdetails.html#network_internal)

**Set up:** **Adapter → Attached to: Internal Network → Name:** type a name, for example `lab-lan`. Every VM with an adapter in a network **with the same name** is connected to the same virtual switch. A typo in the name creates a separate network. If you leave the name empty, VirtualBox uses `intnet`.

**What the VM gets:** nothing. There's no DHCP and no gateway. Either set static addresses, or run a DHCP server in one of the VMs (that's what a router VM does in Level 1).

Static address in Ubuntu (`/etc/netplan/60-lab-lan.yaml`, the same way as in 0L1 Task 4):

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      addresses: [10.10.10.11/24]
```

On Windows: **Settings → Network & internet → Ethernet → IP assignment → Edit → Manual**, IPv4 `10.10.10.21`, mask `255.255.255.0`, no gateway.

Then `ping 10.10.10.11` from the Windows VM. Windows blocks incoming ping by default: allow *File and Printer Sharing (Echo Request – ICMPv4-In)* in Windows Defender Firewall, or test in the other direction.

Command line: `VBoxManage modifyvm lab-ubu-01 --nic2 intnet --intnet2 lab-lan`.

#### The rarely used modes

| Mode | What it is | In this course |
|---|---|---|
| **Not attached** | The card exists but has no cable. The guest sees "network cable unplugged" | Useful to switch a network off without removing the card |
| **Generic driver** | Special drivers: **UDP Tunnel** connects VMs on different hosts, **VDE** connects to a Virtual Distributed Ethernet switch on Linux | Not needed ([UDP Tunnel](https://www.virtualbox.org/manual/topics/networkingdetails.html#network_udp_tunnel)) |
| **Cloud Network** | Connects a local VM to a network in Oracle Cloud Infrastructure | Not needed ([Cloud Networks](https://www.virtualbox.org/manual/topics/networkingdetails.html#network_cloud)) |

#### Lab recipes

##### Recipe A · The course lab (use this by default)

```
                 Internet
                    │
             ┌──────┴──────┐
             │  Host (NAT) │  VirtualBox NAT, one per VM
             └──────┬──────┘
   Adapter 1 = NAT  │  10.0.2.15, gateway 10.0.2.2  → internet, apt, updates
   Adapter 2 = Host-only (vboxnet0, 192.168.56.0/24)
        ┌───────────┼─────────────┬──────────────┐
      Host       lab-ubu-01     lab-ubd-01     lab-win-01
  192.168.56.1  192.168.56.10   .101 (DHCP)    .102 (DHCP)
```

- Internet goes through Adapter 1. The **only** default gateway must be on the NAT adapter.
- SSH and RDP go to the Host-only address. No port forwarding needed.
- Works the same at home, at work and in a café, because nothing depends on your real network.

##### Recipe B · A VM on your home network

One adapter: **Bridged** to your physical card. The VM gets an address from your router, and every device at home can reach it. Good for a media server or a test web site you want to open from your phone. Remember the Wi-Fi caveat and keep the VM updated.

##### Recipe C · An isolated office behind a router VM (preview of Level 1)

```
   Internet ── NAT ── [ router VM ] ── Internal network "lab-lan" (10.10.10.0/24)
                     WAN: Adapter 1 = NAT          ├── lab-ubu-01  10.10.10.11
                     LAN: Adapter 2 = Internal     └── lab-win-01  10.10.10.21
                          10.10.10.1, DHCP server
```

The router VM (OpenWRT in lesson 1N2) has two adapters: NAT to reach the internet and Internal to serve the office. The office VMs have **only** an Internal adapter. They get their addresses, DNS and internet from the router VM, exactly like computers in a real office. Nothing in this lab can disturb your home network.

---

## Practice

### Task 1: Prepare the host

1. Check that hardware virtualization is enabled:
   - **Windows:** Task Manager → Performance → CPU → *Virtualization: Enabled*.
   - **Linux:** `grep -Ec '(vmx|svm)' /proc/cpuinfo` should print a number greater than 0.
   - **Intel Mac:** always enabled.
   If it's disabled, enable *Intel VT-x* / *Intel Virtualization Technology* or *AMD-V* / *SVM Mode* in the BIOS/UEFI.
2. Download the latest VirtualBox for your OS from [virtualbox.org](https://www.virtualbox.org/wiki/Downloads) and install it.
3. Take a tour of **VirtualBox Manager** before you create anything:
   - **Left:** the list of your VMs (empty for now) and **Tools** (Network Manager, Media, Cloud).
   - **Top toolbar:** **New**, **Add** (an existing VM), **Settings**, **Discard**, **Start**. The arrow next to **Start** offers **Headless Start**: the VM runs without a window, like a real server.
   - **File → Tools → Network Manager:** your Host-only networks and NAT Networks. You'll use it in Task 4.
   - **File → Preferences** (**VirtualBox → Settings** on macOS): general options for VirtualBox itself, including the Host key, language and update checks.
   - **Expert mode:** VirtualBox 7 shows a simplified view by default. Switch to **Expert** in the preferences ([Experience levels](https://www.virtualbox.org/manual/topics/configuring-virtualbox.html#gui-experience-level)) so you see every setting from the lesson.
   - **Settings of a VM** (once you've created one) are grouped into **General, System, Display, Storage, Audio, Network, Serial Ports, USB, Shared Folders, User Interface**. You'll use System (CPU, RAM, boot order, nested VT-x), Storage (disks and ISO images) and Network (adapters and modes) the most. The manual describes each page: [Virtual Machine Settings](https://www.virtualbox.org/manual/topics/working-with-vms.html#ct_settings-window).
4. In **File → Preferences** (**VirtualBox → Settings** on macOS), find where VMs are stored (*Default Machine Folder*). If your system disk is small, move it to a bigger drive **before** you create any VMs.

### Task 2: Ubuntu Server VM with SSH

1. Download the latest **Ubuntu Server LTS** ISO from [ubuntu.com](https://ubuntu.com/download/server).
2. Create a VM: 2 vCPU, 2 GB RAM, 25 GB dynamically allocated disk.
   - **New** → name `lab-ubu-01`, choose the ISO. VirtualBox detects *Linux / Ubuntu (64-bit)*.
   - Every field of the wizard is explained in [The New VM wizard](#the-new-vm-wizard) in the guide. The official manual covers it too: [Creating a New Virtual Machine](https://www.virtualbox.org/manual/topics/create-vm.html#tk_create-vm).
3. **Tick "Skip Unattended Installation".** Install Ubuntu yourself. You need to know the installer screens for real servers.
4. Start the VM and go through the installer. Move with **Tab** and the arrow keys, select with **Space**, confirm with **Enter**:

   | Screen | What to choose |
   |---|---|
   | Language, keyboard | English is best for a server: error messages are easier to search |
   | Type of installation | **Ubuntu Server** (not minimized) |
   | Network | Leave DHCP. Note the IP address it shows (`10.0.2.15` with NAT) |
   | Proxy, mirror | Leave empty / default |
   | Storage | **Use an entire disk**, with **Set up this disk as an LVM group** ticked. Confirm the summary: this erases only the *virtual* disk |
   | Profile | Your name, server name `lab-ubu-01`, username and a password. Save them in your password database (Task 5) right away |
   | Ubuntu Pro | **Skip for now** |
   | SSH | Tick **Install OpenSSH server**. Don't import keys yet: that's lesson 0L1 |
   | Featured snaps | Select nothing |

   When it says **Installation complete**, choose **Reboot now**. If it asks you to remove the installation medium, just press **Enter**: VirtualBox ejects the virtual DVD.

   Canonical's own step-by-step guide with screenshots: [Install Ubuntu Server](https://ubuntu.com/tutorials/install-ubuntu-server).
5. After the first boot, update the system and check the IP address:
   ```bash
   sudo apt update && sudo apt full-upgrade -y
   ip a
   ```
6. Connect over SSH from the host. With NAT, add a port forwarding rule first (**Settings → Network → Adapter 1 → Port Forwarding**), or with the VM powered off:
   ```bash
   VBoxManage modifyvm "lab-ubu-01" --nat-pf1 "ssh,tcp,127.0.0.1,2222,,22"
   ```
   Then connect from the host (PowerShell, macOS Terminal or Linux terminal):
   ```bash
   ssh -p 2222 youruser@127.0.0.1
   ```
   Windows 10/11 already has an SSH client. Also try **PuTTY**, because you will see it at many companies.
7. Take a snapshot called `clean-install`.

### Task 3: Windows 11 VM with RDP

1. Download the **Windows 11 Enterprise Evaluation** ISO (free for 90 days) from the [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/), or use a Pro ISO with your own license.
   > **Windows Home can't accept RDP connections.** Use Pro, Enterprise or Education.
2. Create the VM with type **Windows 11 (64-bit)**. VirtualBox adds EFI, Secure Boot and a virtual TPM 2.0 automatically. Use 2–4 vCPU, 4–8 GB RAM and a 64 GB disk.
3. Install Windows and then the **Guest Additions** (**Devices → Insert Guest Additions CD image**, then run the installer from the virtual DVD).
4. Enable Remote Desktop: **Settings → System → Remote Desktop → On**.
5. Connect from the host using any method:
   - **NAT + port forwarding:** host `127.0.0.1:3390` → guest `:3389`, then `mstsc /v:127.0.0.1:3390`;
   - **Host-only or Bridged:** connect straight to the VM's IP address.
   On macOS use *Windows App* (formerly Microsoft Remote Desktop). On Linux use Remmina.
6. Take a snapshot called `clean-install`.

### Task 4: Experiment with network modes

Using your Ubuntu VM, switch between **NAT**, **Bridged**, **Host-only** and **NAT Network**. How to set up each one: [Configuring virtual networks](#configuring-virtual-networks). For each mode, write down:

- the VM's IP address, subnet and default gateway (`ip a`, `ip r`);
- whether the VM can reach the internet (`ping 1.1.1.1`, `curl -I https://ubuntu.com`; remember that ping is unreliable in NAT mode);
- whether you can SSH to it from the host, and how.

Finish with the **NAT + Host-only** two-adapter setup and keep it for the rest of the course.

### Task 5: Document your lab

1. **Naming scheme.** Invent your own scheme for physical machines, VMs and network devices, so that every name tells you what it is and where it runs. For example, `lab-ubu-01`, `lab-win-01`, `pc-home`, `rtr-home`. Write down the rules, not only the names.
2. **Network diagram.** Draw your home router, your home subnet, the host and its IP, and every VM with its IP, its subnet and the forwarded ports. Any tool works: [draw.io](https://app.diagrams.net/), Excalidraw or paper. Save it to your lab notes.
3. **Password database.** Create a separate [KeePassXC](https://keepassxc.org/) database (or a separate folder in your existing one) for the lab: logins, passwords, IP addresses and ports for every machine and service. Never reuse your personal passwords in the lab.

### Done when

- [ ] VirtualBox is installed and hardware virtualization is on
- [ ] Ubuntu Server VM: updated, reachable over SSH from the host
- [ ] Windows 11 VM: Guest Additions installed, reachable over RDP from the host
- [ ] A table of what each network mode did on your network
- [ ] A naming scheme, a network diagram and a password database
- [ ] Both VMs have a `clean-install` snapshot

---

## Q&A: check yourself

1. What is the difference between a host and a guest? Between a Type 1 and a Type 2 hypervisor? Give two examples of each.
2. Why do you need VT-x / AMD-V, and where do you enable it?
3. Your two VMs must talk to each other **and** reach the internet. Which network mode do you choose?
4. Your VM uses a **bridged** network and you can SSH to it from your laptop. What happens to the VM's IP address when you switch it to NAT? Why can't you SSH to it any more?
5. What is a snapshot? What exactly does it save? When should you take one? Is it a backup?
6. Dynamically allocated or fixed-size disk: which one would you choose for a lab, and why?
7. What are Guest Additions, and what stops working without them?
8. How much RAM and CPU would you give a lab VM? Why not give it everything the host has?
9. Is RAID also a form of virtualization?
10. What is host-based storage virtualization? Give an example.
11. What is session-based desktop virtualization, and how is it different from VDI?
12. What is Remote Desktop Services (RDS)?
13. What is the difference between virtualization and cloud computing? Between a VM and a container?
14. Name the types of virtualization and give an example of each.
15. Many articles on the internet say snapshots are useful for backup. The VirtualBox manual says a restore loses everything since the snapshot, and that snapshots depend on the VM's disk. Who is right? When is a snapshot enough, and when do you need a real backup?
16. What is the difference between emulated hardware and paravirtualization?
17. **Scenario:** a small office hires three people who need Windows desktops. Can you create VMs on one server and give each person RDP access? What do you need to think about (hardware, network, licensing, backups)?

## Discussion question

Apart from NAT with port forwarding from Task 2, how else can you set up a VM's network and connect to it over SSH? Compare at least three ways (NAT + port forwarding, Bridged, Host-only, NAT + Host-only). Which one would you use on a laptop that you take to a café, and why?

---

## Extra tasks for self-study

- **Templates.** Prepare clean Ubuntu and Windows VMs and use them as templates, so that new VMs take minutes, not hours. Before you clone, generalize them so every clone is unique:
  - **Ubuntu:** `sudo truncate -s 0 /etc/machine-id` and `sudo rm /etc/ssh/ssh_host_*`, then shut down. On the clone, run `sudo dpkg-reconfigure openssh-server`. Without this, clones get the **same DHCP IP** and the same SSH host keys.
  - **Windows:** run `sysprep /generalize /oobe /shutdown`.
  - When cloning, choose **Generate new MAC addresses for all network adapters**.
  - Try both a **full** and a **linked** clone, and compare their disk usage.
- **Groups.** Organize your VMs into groups in VirtualBox (for example *Templates*, *Linux*, *Windows*). Select VMs, then right-click → **Move to Group → New**.
- **Command line.** Do some of the work without the GUI:
  ```bash
  VBoxManage list vms
  VBoxManage list runningvms
  VBoxManage startvm "lab-ubu-01" --type headless
  VBoxManage snapshot "lab-ubu-01" take "before-experiment"
  VBoxManage controlvm "lab-ubu-01" acpipowerbutton
  ```
  Running a server VM **headless** (with no window) is how you will work with servers from now on: start it, then connect over SSH.
- **Export and import.** Export a VM to an `.ova` file (**File → Export Appliance**), delete it, and import it again. Which of its snapshots survived, and why?
- **Career.** Read the [levels and the skills matrix](../README.md#how-the-course-works) of this course. Which grade do you want to reach in a year? Which tracks interest you most? Write down your answer and come back to it at the end of Level 0.

---

## Tips and Tricks (TaT)

### Keyboard shortcuts that save time

The **Host key** is **Right Ctrl** on Windows and Linux and **Left ⌘** on macOS. Hold it and press:

| Shortcut | What it does |
|---|---|
| Host + **F** | Full-screen mode on/off |
| Host + **C** | Scaled mode: the VM window can be any size |
| Host + **Home** | Opens the VM menu (handy in full screen) |
| Host + **Del** | Sends **Ctrl+Alt+Del** to the guest (pressing the real keys goes to your host) |
| Host + **T** | Takes a snapshot |
| Host + **E** | Saves a screenshot of the VM |
| Host + **P** | Pauses / resumes the VM |
| Host + **H** | Presses the VM's power button (clean shutdown) |

You can change the Host key in the preferences: [Host Key Customization](https://www.virtualbox.org/manual/topics/AdvancedTopics.html#host-key-customize). See also [Capturing and Releasing Keyboard and Mouse](https://www.virtualbox.org/manual/topics/working-with-vms.html#keyb_mouse_normal).

### Useful tricks

- **Name snapshots with a date and a reason**, for example `2026-12-06 before-ssh-hardening`. In a month, `Snapshot 7` means nothing.
- **Linked clones** take seconds and almost no disk space, because they share the parent's disk. Perfect for short experiments: [Cloning a Virtual Machine](https://www.virtualbox.org/manual/topics/working-with-vms.html#clone).
- **Groups:** drag VMs onto each other to create a group, then start or stop the whole group at once: [Using VM Groups](https://www.virtualbox.org/manual/topics/working-with-vms.html#gui-vmgroups).
- **Save the state instead of shutting down:** **Close → Save the machine state** freezes the VM like a laptop lid and resumes it exactly where you left off: [Closing or Saving a VM](https://www.virtualbox.org/manual/topics/working-with-vms.html#ct_save-machine-state).
- **Shared clipboard and drag-and-drop** between host and guest work after you install the Guest Additions and switch them on in **Devices**: [Clipboard](https://www.virtualbox.org/manual/topics/guestadditions.html#guestadd-clipboard), [Drag and Drop](https://www.virtualbox.org/manual/topics/guestadditions.html#guestadd-dnd).
- **Everything in the GUI can be scripted** with `VBoxManage`: [the full command reference](https://www.virtualbox.org/manual/topics/vboxmanage.html). Start with [`list`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-list), [`startvm`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-startvm) and [`snapshot`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-snapshot).
- **VM won't start and you don't know why?** Right-click it → **Show Log**. The answer is usually in the last lines: [The Log Viewer](https://www.virtualbox.org/manual/topics/working-with-vms.html#ct_log-viewer).

### Fun facts

- **Virtualization is older than the PC.** IBM ran virtual machines on its mainframes in the **1960s** (CP-40 and CP-67), long before the first personal computers. VM/370 followed in 1972.
- **x86 wasn't built for it.** For years the PC's processor couldn't be virtualized cleanly. VMware made it work in 1999 by rewriting the guest's code on the fly ("binary translation"). Only in **2005–2006** did Intel (VT-x) and AMD (AMD-V) add the hardware support you enabled in Task 1.
- **VirtualBox has had three owners.** It was created by the German company **innotek** (first release in 2007), bought by **Sun Microsystems** in 2008, and came to **Oracle** when Oracle bought Sun in 2010. That's why it's called *Oracle* VirtualBox today.
- **Your VM thinks it has 25-year-old hardware.** By default VirtualBox emulates an **Intel PRO/1000 MT** network card from the early 2000s, because every operating system has a driver for it. Look at **Settings → Network → Advanced → Adapter Type**.

### Just for fun

- **A VM inside a VM.** Turn on **Nested VT-x/AMD-V** in a VM's **System → Processor** settings, install VirtualBox *inside* that VM and start a VM there. It's slow, but it works, and it's how you'll run labs inside labs later: [Nested Virtualization](https://www.virtualbox.org/manual/topics/AdvancedTopics.html#nested-virt).
- **Time travel.** Install an old operating system you remember from your childhood (or one you've only heard of) in a VM. Take a snapshot, then try to break it as badly as you can, and restore the snapshot. That's the whole point of a lab: nothing you do here can hurt your real computer.

### Tip: say it in an interview

Interviewers love candidates with a home lab, but only if they can talk about it. Use your lab as experience: say clearly that it's **your lab**, never pretend it was a production system, and talk about what went wrong and how you fixed it. Problems you solved are worth more than steps you followed.

Use this structure for every answer: **what the task was → what you did → what you learned or would do differently**. Below are typical questions for this lesson, with example answers. Rewrite them in your own words, with your own details: what really happened in *your* lab.

| They ask | You can say |
|---|---|
| "Do you have any hands-on experience?" | "I run my own virtualization lab in VirtualBox: an Ubuntu Server VM and a Windows 11 VM. I install the systems myself, without unattended installation, and manage them remotely over SSH and RDP." |
| "What's the difference between Type 1 and Type 2 hypervisors?" | Give the definition, then add your experience: "In my lab I use VirtualBox, a Type 2 hypervisor, because it runs on my laptop. For servers I'd choose a Type 1 like Proxmox or ESXi, which is what I'm moving to next." |
| "A user can't connect to a VM. Where do you start?" | "First I check the network mode. In my lab the VMs have two adapters: NAT for internet and Host-only for a stable address I can SSH and RDP to. I learned that NAT alone hides the VM from the host, so you need port forwarding, and that a bridged VM gets no address on many Wi-Fi networks." |
| "What are snapshots for? Are they backups?" | "I take a snapshot before every risky change and name it with the date and the reason, so I can roll back in seconds. But a snapshot isn't a backup: it lives on the same disk and depends on the VM's base disk. For backups you need a separate copy somewhere else." |
| "How do you document your systems?" | "My lab has a naming scheme (for example `lab-ubu-01`), a network diagram with every IP and forwarded port, and a separate KeePassXC database for lab passwords. When something breaks, I check the diagram first." |
| "Tell me about a problem you solved." | Choose a real one from this lesson: a VM that didn't start because virtualization was off in the BIOS, a slow VM because of Hyper-V, an SSH connection refused because of a wrong forwarding rule. Say how you found the cause, not only how you fixed it. |

> **Show, don't just tell.** Put your network diagram and lab README in a public GitHub repository and add the link to your CV. Never publish real passwords or your home IP address.

---

## Troubleshooting

### VirtualBox and the host

| Problem | Likely cause and fix |
|---|---|
| `VT-x is disabled in the BIOS` / `AMD-V is disabled` | Enable virtualization in the BIOS/UEFI |
| VM is very slow, a **green turtle** icon in the status bar (Windows host) | Hyper-V is active, and VirtualBox runs on top of it. Disable *Memory Integrity* (Core Isolation) and run `bcdedit /set hypervisorlaunchtype off` as admin, then reboot. This breaks WSL2 and Docker Desktop, so choose what you need |
| `VERR_VMX_IN_VMX_ROOT_MODE` or a similar error (Linux host) | KVM is holding the CPU's virtualization features. Since kernel 6.12, add `kvm.enable_virt_at_load=0` to the kernel parameters, or unload `kvm_intel` / `kvm_amd` |
| `Kernel driver not installed (rc=-1908)` (Linux host) | The `vboxdrv` module isn't loaded. With Secure Boot on, the modules must be signed (enroll a MOK key), or install VirtualBox from your distribution's packages, which handle this |
| Can't create a Host-only network with your own range (Linux/macOS host) | By default only `192.168.56.0/21` is allowed. Add other ranges to `/etc/vbox/networks.conf` |
| Mouse or keyboard stuck inside the VM | Press the **Host key**: Right Ctrl on Windows and Linux, Left ⌘ on macOS |
| VM screen doesn't resize | Install the Guest Additions |
| `Connection refused` on SSH | `openssh-server` isn't installed or running (`sudo systemctl status ssh`), or the port forwarding rule is wrong |
| SSH or RDP `Connection timed out` | Wrong IP or network mode, or a firewall in the guest is blocking the port |

### Network

#### Check from inside the guest

| What | Linux | Windows |
|---|---|---|
| Addresses of all adapters | `ip a` | `ipconfig /all` |
| Default gateway | `ip r` | `ipconfig` or `route print` |
| DNS servers | `resolvectl status` | `ipconfig /all` |
| Reach the gateway | `ping -c 3 10.0.2.2` (NAT) | `ping 10.0.2.2` |
| Reach the internet | `curl -I https://ubuntu.com` | `curl.exe -I https://ubuntu.com` |
| Name resolution | `resolvectl query ubuntu.com` | `nslookup ubuntu.com` |

#### Common network problems

| Symptom | Likely cause | Fix |
|---|---|---|
| VM has an address `169.254.x.x` (Windows) or no IPv4 address (Linux) | No DHCP on that network: Internal network, or DHCP turned off on Host-only, or Bridged to the wrong card | Set a static IP, enable DHCP in Network Manager, or pick the right physical card |
| VM has internet but you can't SSH from the host | NAT without port forwarding | Add a rule ([NAT](#nat)) or add a Host-only adapter ([recipe A](#recipe-a--the-course-lab-use-this-by-default)) |
| You can SSH but `apt update` fails | Only Host-only, no NAT adapter, or a gateway set on the Host-only adapter | Add a NAT adapter. Remove the gateway from the Host-only config |
| Two VMs have the same IP | Both are on plain NAT (they always get `10.0.2.15`), or a clone kept the same machine ID / MAC | Use NAT Network or Host-only for VM-to-VM traffic. Regenerate the MAC and reset `/etc/machine-id` on clones (see [Extra tasks](#extra-tasks-for-self-study)) |
| VMs on an Internal network can't see each other | Different network names, or different subnets | Check the name in each VM's adapter settings, character by character. Use the same subnet |
| Bridged VM gets no address over Wi-Fi | The Wi-Fi network rejects the rewritten MAC | Use NAT + Host-only, or a cable |
| `ping` fails in NAT mode, but web pages work | ICMP is limited in NAT | Test with `curl` instead |
| Adapter names in Linux don't match what you expect | Adapter order or type changed | Match by MAC address: `ip link` vs **Settings → Network → Advanced** |

Further reading in the official manual: [Virtual Networking](https://www.virtualbox.org/manual/topics/networkingdetails.html), [Fine Tuning the NAT Engine](https://www.virtualbox.org/manual/topics/AdvancedTopics.html#changenat), [Network Performance](https://www.virtualbox.org/manual/topics/networkingdetails.html#network_performance).

---

## Answer key (for mentors)

1. The host is the physical machine, the guest is the OS inside a VM. Type 1 runs on bare metal (ESXi, Proxmox/KVM, Hyper-V), Type 2 runs on top of a host OS (VirtualBox, VMware Workstation).
2. They let the CPU run guest code directly and safely. Without them, VMs are very slow or don't start (64-bit guests need them). They are enabled in the BIOS/UEFI.
3. NAT Network, or Host-only/Internal for VM ↔ VM plus NAT for the internet on a second adapter.
4. In NAT mode the VM gets `10.0.2.15` behind VirtualBox's own NAT. The host and the LAN can't reach that address, so you need port forwarding.
5. A saved point-in-time state: the VM settings, the disk state (changes after it go to a differencing image) and, if the VM was running, its memory. Take one before updates or risky changes. It's not a backup, because it's stored with the VM and depends on its disk.
6. Dynamic for a lab: it saves disk space. Fixed for production-like performance tests, or when the host disk must never fill up unexpectedly.
7. Guest drivers and tools. Without them: no screen auto-resize, shared clipboard, shared folders or drag and drop, and slower graphics.
8. Enough for the job (for example, 2 vCPU / 2 GB for Ubuntu Server). The host needs resources too. Overcommitting RAM makes everything swap, and more vCPUs than physical cores slows everything down.
9. In a broad sense, yes: storage virtualization. Several physical disks are presented as one logical disk.
10. The virtualization layer is software or drivers on the server itself, which combines disks into virtual volumes: LVM on Linux, ZFS, Windows Storage Spaces. The other kinds are array-based and network-based (SAN).
11. Many users share one server, each in their own session (RDS, Citrix). VDI gives every user their own VM. Session-based uses fewer resources. VDI gives more isolation and per-user customization.
12. The Windows Server role, formerly called Terminal Services, for session-based desktops and published applications (RemoteApp). Users connect to desktops or applications on a central server, not to their own VMs. It requires RDS CALs (client access licenses).
13. Cloud computing is renting resources over the internet with pay-as-you-go pricing. Virtualization is the technology the cloud runs on. A VM includes a full guest OS. A container packs only the application and its dependencies and shares the host's kernel, so it is lighter and starts faster.
14. Server (VirtualBox, Proxmox), desktop (VDI, RDS), storage (RAID, LVM, SAN), network (VLANs, SDN, NFV), application (App-V, containers), data (a data virtualization layer).
15. Both, for different jobs. A snapshot is a quick undo for testing and before risky changes, and backup software uses snapshots to copy a running VM consistently. But a snapshot alone is not a backup: it lives on the same storage and dies with it. A backup is a separate copy in another place.
16. Emulation imitates real hardware, so any guest works with its standard drivers, but it's slower. With paravirtualization the guest knows it's virtual and uses special drivers (virtio) that talk to the hypervisor directly, which is faster.
17. Technically yes, but think about: enough CPU, RAM and disk for three VMs plus the host; network access (VPN, never RDP open to the internet); licensing (each Windows client VM needs a license and VDI rights, or use Windows Server with RDS and CALs instead); backups; and what happens when that one server fails.
