# Extra Labs: VirtualBox Power Tools

> 🚧 **Work in progress.** These labs are drafts under review. Content, commands and tasks may still change.

Optional, practical labs for your home lab. They aren't part of the main path, and no lesson depends on them, but each one solves a real problem you're likely to meet: VirtualBox won't start, the laptop has too little memory, building VMs takes too long, the disk is full, you want a "real" office network, or you need Proxmox without a spare PC.

**This is not a copy of the VirtualBox manual.** The manual explains every feature, one by one. These labs start from a **problem**, solve it from start to finish, show how to check the result, and explain what goes wrong. Each lab links to the exact manual sections for more detail.

## The labs

| ID | Lab | Solves | Best time to take it | Time |
|---|---|---|---|---|
| EL1 | [When VirtualBox Fails](EL1%20When%20VirtualBox%20Fails.md) | VMs won't start, are very slow, or behave strangely | As soon as something goes wrong, or right after [0C1](../0%20-%20Trainee/0C1%20Virtualize%20Everything.md) | 2–3 h |
| EL2 | [A Lab on 8 GB of RAM](EL2%20A%20Lab%20on%208%20GB%20of%20RAM.md) | Your computer is too small to run the lab comfortably | Before or during 0C1 | 1–2 h |
| EL3 | [Lab Command Center](EL3%20Lab%20Command%20Center.md) | Too much clicking: start, stop and snapshot the whole lab with one command | After [0L2](../0%20-%20Trainee/0L2%20The%20Linux%20Command%20Line.md) or [0A1](../0%20-%20Trainee/0A1%20Your%20First%20Script%20and%20Your%20First%20Backup.md) | 2–3 h |
| EL4 | [Templates and Linked Clones](EL4%20Templates%20and%20Linked%20Clones.md) | Installing every new VM from scratch takes an hour | After [0L1](../0%20-%20Trainee/0L1%20Linux%20Basics.md) | 2–3 h |
| EL5 | [Moving and Resizing VMs](EL5%20Moving%20and%20Resizing%20VMs.md) | A full virtual disk, a full host disk, or a new computer | When you need it | 2–3 h |
| EL6 | [A Router VM and a Small Office Network](EL6%20A%20Router%20VM%20and%20a%20Small%20Office%20Network.md) | You want a network that works like a real office, behind your own router | After [0N1](../0%20-%20Trainee/0N1%20How%20Networks%20Work.md), before 1N1 | 3–4 h |
| EL7 | [Proxmox Inside VirtualBox](EL7%20Proxmox%20Inside%20VirtualBox.md) | You want to do Level 1 on Proxmox but have no spare PC | Before 1C1 | 3–4 h |

EL3 and EL4 work well together: once you have a template, a script can create a new VM in seconds. EL6 is easier with the template from EL4.

## How each lab is built

Every lab follows the same pattern:

1. **The problem** and what you'll have at the end.
2. **How it works**: just enough theory to understand the steps.
3. **Steps**, with commands for Windows, macOS and Linux hosts where they differ.
4. **Check that it works**.
5. **Break it on purpose**: a small break-fix exercise.
6. **Tips and Tricks**, with a fun fact and an interview tip.
7. **Troubleshooting** and the **official documentation** for more detail.

## Before you start any lab

- Finish [0C1 · Virtualize Everything](../0%20-%20Trainee/0C1%20Virtualize%20Everything.md): every lab assumes you know the VirtualBox basics and the lab naming scheme.
- **Take snapshots** of the VMs a lab changes.
- The labs are written for **Oracle VirtualBox 7.x** on x86-64 hosts. Commands use `VBoxManage`. On Windows its full path is `"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"`; on Linux you can also type `vboxmanage`.

## IP addresses used in the extra labs

They extend the course's IP plan for the Host-only network `192.168.56.0/24`:

| Address | Machine | Lab |
|---|---|---|
| `.10`, `.11`, `.12` | `lab-ubu-01`, `lab-ubd-01`, `lab-ubu-02` | Main course |
| `.20` | `lab-win-01` | Main course |
| `.13`–`.19` | VMs cloned from the template | EL4 |
| `.30` | `lab-rtr-01`, management address of the router | EL6 |
| `10.10.10.0/24` | The "office" network behind the router (Internal network `office-lan`) | EL6 |
| `10.0.3.0/24` | NAT Network `pve-net`: Proxmox at `.10`, its guests from `.100` | EL7 |
