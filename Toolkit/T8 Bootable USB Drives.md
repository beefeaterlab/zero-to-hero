# T8 · Bootable USB Drives

> 🚧 **Work in progress.** This guide is a draft under review. Content and steps may still change.

| | |
|---|---|
| **Type** | Toolkit guide · [all Toolkit guides](README.md) |
| **When** | Before lesson 1C1, if you install Proxmox on a spare PC. Useful any time you need to install or rescue a real computer |
| **Time** | 30–45 minutes, plus download time |
| **You will need** | A USB stick of **8 GB or more** whose contents you don't need (it will be **erased**), an ISO file |

## Why this guide

VMs install from an ISO file with one click. Real computers need a **bootable USB stick**: for installing Proxmox on a spare PC (1C1), reinstalling a laptop, or starting a broken computer from a "live" system to rescue its data. Every admin keeps one or two in a drawer.

### What you will have at the end

- A verified ISO, written correctly to a USB stick, for Ubuntu or Proxmox VE.
- The ability to boot a computer from it, including the boot menu and the UEFI settings that usually get in the way.

> **Writing an ISO erases the whole USB stick**, and choosing the wrong disk erases the wrong disk. Unplug other USB drives before you start, and read the device name twice.

---

## Step 1: Download and verify the ISO

Official sources only:

| System | Where |
|---|---|
| Ubuntu (Desktop or Server) | [ubuntu.com/download/desktop](https://ubuntu.com/download/desktop), [ubuntu.com/download/server](https://ubuntu.com/download/server) |
| Proxmox VE | [proxmox.com/en/downloads](https://www.proxmox.com/en/downloads) |
| Windows 11 | [microsoft.com/software-download/windows11](https://www.microsoft.com/software-download/windows11): its **Media Creation Tool** makes the USB stick for you |

Check the SHA-256 checksum against the value on the download page, as in [T3](T3%20Terminal%20and%20Remote%20Access.md#step-6-check-every-download). A damaged ISO produces a stick that fails in strange ways halfway through the installation.

## Step 2: Write the ISO to the stick

### On Windows: Rufus

1. Download **Rufus** from [rufus.ie](https://rufus.ie/) (the portable version needs no installation).
2. **Device:** your USB stick. Check its size and name.
3. **Boot selection:** **SELECT** → your ISO.
4. **Partition scheme:** **GPT**, target system **UEFI** (any computer from the last ten years).
5. **START**. Rufus may ask how to write the image:
   - **Ubuntu:** *ISO Image mode* (recommended) is fine.
   - **Proxmox VE:** choose **DD Image mode**. Proxmox's documentation says Rufus only works with it.
6. Confirm that all data on the stick will be destroyed, and wait.

### On Ubuntu: Startup Disk Creator or `dd`

**Graphical:** open **Startup Disk Creator** (`sudo apt install usb-creator-gtk` if it's missing) → choose the ISO and the stick → **Make Startup Disk**. It works for Ubuntu ISOs. For other ISOs, use **Disks** → select the stick → **⋮ → Restore Disk Image**, or `dd`.

**Command line, `dd`** (works for any ISO, including Proxmox):

```bash
lsblk                                   # find the stick: e.g. sdb, 14.9G, with RM (removable) = 1
sudo umount /dev/sdb?* 2>/dev/null      # unmount its partitions, if mounted
sudo dd if=proxmox-ve.iso of=/dev/sdb bs=4M status=progress conv=fsync
```

`of=` is the **whole device** (`/dev/sdb`), not a partition (`/dev/sdb1`). A wrong letter here overwrites another disk, and `dd` doesn't ask. Read `lsblk` twice.

### On macOS: `dd`

```bash
diskutil list                           # find the stick: e.g. /dev/disk4 (external, physical)
diskutil unmountDisk /dev/disk4
sudo dd if=proxmox-ve.iso of=/dev/rdisk4 bs=4m
diskutil eject /dev/disk4
```

`rdisk` (raw disk) is much faster than `disk`. Same warning: check the number. Ubuntu's official tutorial for macOS uses a graphical tool instead, if you prefer.

## Step 3: Boot from the stick

1. Plug the stick into the target computer and switch it on.
2. Press the **boot menu key** right away, repeatedly: often `F12`, `F11`, `F10`, `F8` or `Esc`, depending on the maker (it's usually shown briefly on screen, or in the manual). Choose the entry with **UEFI** and the stick's name.
3. No boot menu? Enter the firmware setup (`F2`, `Del`) and move USB to the top of the **Boot order**.

**If it doesn't boot:**

| Symptom | Check |
|---|---|
| The stick isn't in the boot menu | Written in the wrong mode (try DD mode in Rufus), or USB boot disabled in the firmware |
| *Secure Boot violation* or similar | Ubuntu and recent Proxmox VE versions support Secure Boot. For other systems, temporarily turn **Secure Boot** off in the firmware, and back on afterwards |
| It boots to a black screen | Try another USB port (USB 2 ports are often more reliable for booting), or the installer's "safe graphics" option |

## Step 4: Use it as a rescue system (Ubuntu)

An Ubuntu Desktop stick is also a **live system**: choose **Try Ubuntu** instead of installing. You get a working desktop without touching the computer's disk. Admins use it to:

- copy files from a computer whose Windows won't start (the disks appear in the file manager);
- test hardware: does the network card work, is the disk visible (`lsblk`, **Disks** app with SMART data);
- check a disk before reusing a PC as a lab server.

Nothing you do in a live session is kept after a restart, unless you save it to a disk.

---

## Check that it works

- [ ] The ISO's checksum matches the vendor's.
- [ ] The stick boots on a real computer, into the installer or a live session.
- [ ] You know your computer's boot menu key, and wrote it in your lab notes.
- [ ] (Ubuntu stick) In a live session, you opened the computer's internal disk and read a file.

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| Label your sticks (tape and a pen): system, version, date | Six months later, you'll know which stick is what |
| Windows: `Shift` + **Restart** → **Use a device** | Boots from USB from inside Windows, without hunting for the boot menu key |
| Linux: `sudo efibootmgr` | Lists and changes UEFI boot entries from a running system |
| Windows: `diskpart` → `list disk`, `select disk N`, `clean` | Wipes a stick that Windows can no longer format after `dd`. **Select the right disk number** |
| Many ISOs on one stick | [T12 Ventoy](T12%20Ventoy%20-%20Many%20ISOs%20on%20One%20USB%20Stick.md): install it once, then copy ISOs onto the stick and choose one from a menu at boot |
| A test without a real PC | Most hypervisors can't boot from a physical USB stick easily. Test the ISO itself in a VM, and the stick on a real computer |

### Fun facts

- **Bootable CDs needed their own standard.** The El Torito specification from 1995 defined how a computer can boot from a CD-ROM. USB sticks often still boot today using "hybrid ISO" images that pretend to be a CD **and** a hard disk at the same time.
- **"ISO" comes from a standard, not a file type.** The name refers to ISO 9660, the international standard for CD file systems from 1988.
- **`dd` is older than most of its users.** It appeared in Unix in the 1970s, and its unusual `if=` and `of=` syntax copies the style of an IBM mainframe command. Admins jokingly call it "disk destroyer", because one wrong letter wipes the wrong disk.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "A laptop doesn't start Windows, and the user needs one file urgently. What do you do?" | "Boot it from a live Ubuntu USB stick, copy the file from the internal disk to another stick or the network, and only then start repairing Windows. I keep a verified live stick for exactly that." |
| "How do you install a server without a CD drive?" | "A bootable USB stick from the verified vendor ISO, written with Rufus or `dd`, in the right mode: Proxmox, for example, needs DD mode. Then the boot menu, and UEFI and Secure Boot settings if it doesn't boot. I installed Proxmox on a spare PC that way." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| The installer stops with read errors | Damaged ISO or bad stick. Check the checksum; try another stick |
| Windows says the stick needs to be formatted | Normal after writing a Linux ISO: Windows can't read its file system. **Don't** format it, unless you want to reuse the stick |
| The stick shows only a few MB in Windows after use | Its partitions come from the ISO. To reuse it: `diskpart` `clean`, then format it |
| `dd: failed to open '/dev/sdb': Permission denied` | Forgot `sudo` |
| macOS: `Resource busy` | Run `diskutil unmountDisk` first |
| Proxmox installer doesn't start from a Rufus stick | Written in ISO mode. Write it again in **DD Image mode** |

## Official documentation

- Ubuntu: [Create a bootable USB stick on Windows](https://ubuntu.com/tutorials/create-a-usb-stick-on-windows) · [on Ubuntu](https://ubuntu.com/tutorials/create-a-usb-stick-on-ubuntu) · [on macOS](https://ubuntu.com/tutorials/create-a-usb-stick-on-macos) · [How to verify your Ubuntu download](https://ubuntu.com/tutorials/how-to-verify-ubuntu) · [`dd(1)`](https://manpages.ubuntu.com/manpages/noble/en/man1/dd.1.html)
- Proxmox: [Prepare installation media](https://pve.proxmox.com/wiki/Prepare_Installation_Media) · [Downloads](https://www.proxmox.com/en/downloads)
- [Rufus](https://rufus.ie/) · Microsoft: [Download Windows 11](https://www.microsoft.com/software-download/windows11) · [Secure Boot](https://learn.microsoft.com/windows-hardware/design/device-experiences/oem-secure-boot)
