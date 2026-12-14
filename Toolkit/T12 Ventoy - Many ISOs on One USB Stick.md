# T12 · Ventoy: Many ISOs on One USB Stick

> 🚧 **Work in progress.** This guide is a draft under review. Content and steps may still change.

| | |
|---|---|
| **Type** | Toolkit guide · [all Toolkit guides](README.md) |
| **When** | After [T8](T8%20Bootable%20USB%20Drives.md). Useful from Level 1 on, when you install and rescue real computers more often |
| **Time** | 45–60 minutes, plus download time |
| **You will need** | A USB stick of **32 GB or more** whose contents you don't need (it will be **erased** once), the ISOs you want on it, a real computer to boot |

## Why this tool

In T8 you wrote **one** ISO to **one** stick. The next time you need a different installer, you erase the stick and write it again. Admins who install and repair computers every week end up with a drawer of labelled sticks, and the one they need is always out of date.

**Ventoy** is free and open source. You install it on a USB stick **once**. After that, the stick has a normal data partition: you **copy ISO files onto it** like any other files. When you boot from the stick, Ventoy shows a menu of every ISO it finds, and you pick one. Adding Ubuntu, Proxmox, Windows 11 and a rescue system to the same stick is a matter of copying files. Updating one is deleting the old ISO and copying the new one.

### What you will have at the end

- A Ventoy stick with several verified ISOs: Ubuntu Desktop (live system and installer), Ubuntu Server, and others you need.
- The ability to boot it on a real computer, with Secure Boot **on**.
- A folder structure and a small `ventoy.json` configuration.
- Optionally, an Ubuntu live system that **keeps** your changes between restarts (persistence).
- Knowing when Ventoy is the right tool, and when a single-ISO stick from T8 is better.

> **Installing Ventoy erases the whole USB stick.** Unplug other USB drives first, and check the device name and size twice, exactly as in T8. After this one installation, copying ISOs erases nothing.

---

## Step 1: Download and verify

Download from the official site: [ventoy.net/en/download.html](https://www.ventoy.net/en/download.html). The files are hosted on the project's GitHub releases and SourceForge pages, linked from there.

| Host | Package |
|---|---|
| **Windows** | `ventoy-1.1.xx-windows.zip` |
| **Linux** | `ventoy-1.1.xx-linux.tar.gz` |
| **macOS** | No installer. Install the stick from Windows or Linux (a VM with USB passthrough works), then **copying ISOs** works from macOS as usual |

Check the **SHA-256** checksum against the value published with the release, as in [T3](T3%20Terminal%20and%20Remote%20Access.md#step-6-check-every-download). Ventoy writes a boot loader to your stick, so a tampered download would run before any operating system starts. Never take Ventoy from a mirror or a "tools pack".

Unpack it: on Windows, **Extract All** (don't run it from inside the zip); on Linux, `tar xzf ventoy-1.1.*-linux.tar.gz`.

## Step 2: Install Ventoy on the stick

### On Windows: Ventoy2Disk

1. In the unpacked folder, run **`Ventoy2Disk.exe`**.
2. **Device:** your USB stick. By default only USB drives are listed. Check the size and the name.
3. **Option → Secure Boot Support:** make sure it's ticked (see Step 4).
4. **Option → Partition Style:** **GPT** for computers from the last ten years. **MBR** if you also need to boot very old PCs. The choice only matters at installation.
5. **Install**. Confirm twice that the stick will be erased.

### On Linux: the script or the GUI

Find the stick, as in T8:

```bash
lsblk                                   # e.g. sdb, 29.8G, RM (removable) = 1
cd ventoy-1.1.*/
sudo sh Ventoy2Disk.sh -i -g -s /dev/sdb
```

| Option | Means |
|---|---|
| `-i` | Install (refuses if Ventoy is already on the stick) |
| `-I` | Force install, even over an existing Ventoy. Erases everything |
| `-u` | **Update** Ventoy, keep your ISOs |
| `-g` | GPT partition style (default is MBR) |
| `-s` | Secure Boot support |
| `-r 4096` | Leave 4096 MB unused at the end of the stick, for a partition of your own |

`/dev/sdb` is the **whole device**, not a partition. If you prefer a window: `sudo ./VentoyGUI.x86_64`, which looks like the Windows tool.

### What you get

Ventoy creates two partitions:

| Partition | Size | What it is |
|---|---|---|
| **Ventoy** | Almost the whole stick, **exFAT** | Your data partition. ISOs go here. Readable on Windows, macOS and Linux |
| **VTOYEFI** | About 32 MB, FAT | Ventoy's boot files. **Don't change anything here** |

## Step 3: Copy the ISOs

Copy your **verified** ISOs (T8, Step 1) to the **Ventoy** partition. A clear folder structure helps when the stick fills up:

```
Ventoy/
├── linux/
│   ├── ubuntu-24.04.x-desktop-amd64.iso
│   └── ubuntu-24.04.x-live-server-amd64.iso
├── windows/
│   └── Win11_xx_English_x64.iso
├── tools/
│   └── (rescue and disk tools you use)
└── ventoy/
    └── ventoy.json          ← configuration, Step 6
```

Ventoy searches all folders. Names with spaces or non-English letters sometimes cause trouble: keep file names simple.

On Linux, wait for the copy to finish **before** you unplug the stick. Large files sit in memory first:

```bash
cp ~/Downloads/ubuntu-24.04*-desktop-amd64.iso /media/$USER/Ventoy/linux/
sync                                    # returns when everything is really on the stick
```

Then eject the stick from the file manager.

**Ventoy also boots** Windows installers (`.wim`), disk images (`.img`), virtual disks (`.vhd`, `.vhdx`) and UEFI programs (`.efi`), and ISOs larger than 4 GB. The project has tested more than 1,400 images: see the [list of tested images](https://www.ventoy.net/en/isolist.html).

## Step 4: Boot it, with Secure Boot

Boot the computer from the stick with the **boot menu key**, as in T8, Step 3. You see the Ventoy menu: a list of your ISOs. Choose one, then **Boot in normal mode**.

**The first time with Secure Boot on**, most computers stop with a blue screen about a key or a verification failure. That's expected: the computer doesn't know Ventoy's key yet. Ventoy brings a tool to **enrol** (register) its key, once per computer:

1. On the blue screen, choose to enrol a key **from disk**.
2. Select the **VTOYEFI** partition and the key file Ventoy placed there.
3. Confirm, and reboot. From now on, this computer boots the Ventoy stick with Secure Boot on.

The exact screens change between versions, so follow the animation on the official [Secure Boot page](https://www.ventoy.net/en/doc_secure.html). Version 1.1.13 and newer use a new key (because of Microsoft's 2023 UEFI certificate change): if you enrolled an older Ventoy before, enrol again.

**If it still doesn't boot:** some computers need **Allow Microsoft 3rd Party UEFI CA** enabled in the firmware. If that option doesn't exist, turn Secure Boot off **for this boot**, and back on afterwards.

> **Why enrolling is a real decision.** A key you enrol is trusted by that computer's firmware from now on. On your own lab PC, that's your choice. On a company computer, **don't enrol anything**: it changes the computer's security settings, and the security team will want to know. Ask first.

## Step 5: When an ISO doesn't boot: the other modes

Most ISOs boot in **normal mode**. If one stops with an error or a black screen, try the modes in this order (the Ventoy menu offers them after you select the ISO, or press `h` / `F1` in the menu for the keys):

| Mode | What it does | Use it for |
|---|---|---|
| **Normal** | Ventoy makes the ISO look like a real CD to the boot loader inside it | Almost everything |
| **GRUB2 mode** | Ventoy starts the ISO's own GRUB boot loader instead | Some Linux ISOs that fail in normal mode |
| **Memdisk** (`Ctrl+d` before you select the ISO) | Loads the whole ISO into RAM first | Small tool ISOs (under about 1 GB) that don't boot otherwise |

`F5` opens **Tools**: among them a **checksum** check of an ISO directly on the stick, useful when an ISO fails halfway through.

**Proxmox VE:** recent Ventoy versions boot the Proxmox installer, but Proxmox's own documentation recommends writing its ISO directly (T8, DD mode). For the server you build in 1C1, use the single-ISO stick from T8. A failed installation costs more time than writing a stick.

## Step 6: Configure it with `ventoy.json`

Ventoy reads an optional configuration file from `/ventoy/ventoy.json` on the **Ventoy** partition (the big one, not VTOYEFI). A small, useful start:

```json
{
  "control": [
    { "VTOY_DEFAULT_SEARCH_ROOT": "/linux" },
    { "VTOY_MENU_TIMEOUT": "10" }
  ],
  "menu_alias": [
    { "image": "/linux/ubuntu-24.04.x-desktop-amd64.iso", "alias": "Ubuntu 24.04 Desktop: live and installer" }
  ]
}
```

Adjust the file names to your ISOs. The file must be valid JSON (no comments, no trailing commas): check it in VS Code (T4), which marks errors in red. If Ventoy ignores your settings, a JSON error is the usual reason.

Don't want to write JSON by hand? **VentoyPlugson** (included in the download) opens a web page where you click your settings together: `VentoyPlugson.exe` on Windows, `sudo sh VentoyPlugson.sh /dev/sdb` on Linux, then open `http://127.0.0.1:24681`. It saves `ventoy.json` and keeps a backup of the old one.

The [plugin overview](https://www.ventoy.net/en/plugin_entry.html) lists everything you can configure: themes, menu names, hiding folders, automatic installations, and more.

## Step 7: A live Ubuntu that remembers (optional)

In T8 you learned that a live session forgets everything at restart. Ventoy can add a **persistence** file: a disk image where the live system keeps your changes, such as installed tools, settings and saved files.

On Linux, with the script from the Ventoy download (or the [official script](https://www.ventoy.net/en/plugin_persistence.html)):

```bash
sudo sh CreatePersistentImg.sh -s 4096          # 4 GB ext4 image, label casper-rw (for Ubuntu)
mkdir -p /media/$USER/Ventoy/persistence
cp persistence.dat /media/$USER/Ventoy/persistence/ubuntu-desktop.dat
sync
```

Then connect it to the ISO in `ventoy.json`:

```json
{
  "persistence": [
    { "image": "/linux/ubuntu-24.04.x-desktop-amd64.iso", "backend": "/persistence/ubuntu-desktop.dat" }
  ]
}
```

(If your file already has `control` and `menu_alias`, add `"persistence"` as another key in the same outer `{ }`.)

Boot the ISO, choose the persistence file when asked, install something (`sudo apt install htop`), reboot, and check that it's still there. Now your rescue stick carries your own tools.

> Anything saved in persistence is stored **unencrypted** on the stick. Don't keep passwords, keys or customer data there. For files you carry around, use a VeraCrypt container ([T11](T11%20VeraCrypt%20-%20Encrypted%20Containers%20and%20Drives.md)).

## Step 8: Update Ventoy, keep the ISOs

New Ventoy versions fix boot problems with new ISOs and computers. Updating changes only Ventoy's boot files; your ISOs, folders and `ventoy.json` stay:

- **Windows:** run the new `Ventoy2Disk.exe` → **Update** (not Install).
- **Linux:** `sudo sh Ventoy2Disk.sh -u /dev/sdb`

The tool shows **two** version numbers: the one in the package and the one on the stick. **Install** would erase the stick; **Update** won't.

---

## Single ISO or Ventoy?

| Situation | Better choice | Why |
|---|---|---|
| Installing your lab server (1C1), Proxmox | Single-ISO stick (T8) | Exactly what the vendor tested and documents |
| A stick in your bag for "whatever comes up" | **Ventoy** | Installers, live and rescue systems in one place, updated by copying files |
| Installing many different systems in a week | **Ventoy** | No rewriting between installations |
| A company laptop with locked firmware and Secure Boot | Single-ISO stick, or the company's own deployment (network install, 2S2) | No key to enrol, no policy questions |
| Giving a stick to a user to reinstall their own PC | Single-ISO stick | One choice, nothing to get wrong |

---

## Check that it works

- [ ] The Ventoy download's SHA-256 checksum matches the published value.
- [ ] Ventoy is installed on the stick, and the **Ventoy** partition opens on your host.
- [ ] At least two verified ISOs are on the stick, in folders.
- [ ] The stick boots on a real computer **with Secure Boot on**, and you can explain what enrolling the key did.
- [ ] Your `ventoy.json` works: the alias or timeout you set is visible in the menu.
- [ ] (Optional) Something you installed in a persistent Ubuntu live session survived a reboot.
- [ ] You know the difference between **Install** and **Update** in Ventoy2Disk, and wrote it in your lab notes.

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| Keep a `README.txt` on the Ventoy partition with each ISO's version, date and checksum | Six months later you know what's on the stick and whether it's still current. Like the tape label in T8, but complete |
| `F5` → checksum in the Ventoy menu | Checks an ISO right on the stick, when you suspect a damaged copy |
| `-r` (Linux) or **Option → Partition Configuration** (Windows) to reserve space | Keeps room at the end of the stick for a separate partition, for example a small one for a VeraCrypt volume (T11) |
| Reformat the Ventoy partition as **NTFS** | Allowed, and helps with very large files on older systems. Avoid ext4 or XFS: the stick then can't install Windows and Windows can't read it |
| Test in a VM | Most hypervisors can't boot from a physical stick easily. Test new ISOs in a VM first (as in T8), then on the stick |
| A fast stick or a USB SSD | Ventoy reads the ISO straight from the stick. A USB 3 stick with good read speed makes live systems usable; a cheap slow one makes them painful |
| Windows installation: `VTOY_WIN11_BYPASS_CHECK` | Ventoy can skip Windows 11's TPM and CPU checks for old lab PCs. Fine for a lab PC you own; never for computers you install for others, which must meet the requirements to stay supported |

### Fun facts

- **One stick, hundreds of systems.** A Ventoy stick doesn't care how many ISOs it carries: people keep dozens of distributions on one large drive and pick from the menu, something that needed a specialist multi-boot tool and a lot of patience before.
- **It pretends to be a CD.** In normal mode, Ventoy shows the ISO to its boot loader as if it were a real CD-ROM drive. That's why it works with so many systems that were never designed to boot from a file on a USB stick.
- **Secure Boot has a "middleman".** Most Linux systems boot with Secure Boot thanks to a small program called **shim**, signed by Microsoft, which in turn checks the Linux boot loader. Enrolling a key adds your own trusted name to shim's list (the MOK, *Machine Owner Key*). Ventoy uses the same mechanism.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "How do you keep installation and rescue media?" | "I keep a Ventoy stick with verified ISOs: Ubuntu live and server, Windows, and a few tools. I update it by copying new ISOs and keep a list with versions and checksums on it. For a critical install, like a hypervisor, I write the vendor's ISO to its own stick, because that's what the vendor supports." |
| "The Ventoy stick shows a Secure Boot error. What do you do?" | "On my own machine I enrol Ventoy's key once through the MOK manager. On a company machine I wouldn't change Secure Boot keys without approval: I'd use a single vendor ISO stick, which boots with the standard Microsoft-signed boot loaders." |
| "What does Secure Boot actually protect against?" | "Against unsigned or tampered code running before the operating system, such as bootkits. The firmware only starts boot loaders signed with a trusted key, which is why enrolling a new key is a security decision." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| The ISO isn't in the Ventoy menu | Copied to VTOYEFI instead of the Ventoy partition, copy not finished (`sync`, eject properly), a hidden folder, or `VTOY_DEFAULT_SEARCH_ROOT` points elsewhere |
| Blue Secure Boot screen at every boot | The key isn't enrolled yet on this computer, or you updated from a Ventoy older than 1.1.13. Enrol it (Step 4) |
| An error screen instead of Ventoy's key screen | Enable **Allow Microsoft 3rd Party UEFI CA** in the firmware, or turn Secure Boot off for this boot |
| An ISO starts, then fails or shows a black screen | Try GRUB2 mode or Memdisk (Step 5). Check the ISO's checksum (`F5`). Update Ventoy: new versions fix boot problems |
| `ventoy.json` settings are ignored | Invalid JSON (check in VS Code), wrong location (must be `/ventoy/ventoy.json` on the **Ventoy** partition), or wrong ISO path in `image` |
| Persistence doesn't keep changes | Wrong label for the system (Ubuntu needs `casper-rw`), wrong path in `backend`, or you chose "without persistence" at boot |
| Ventoy2Disk says the stick already has Ventoy | Use **Update** to keep the files, or **Install** (Linux `-I`) only if you really want to erase it |
| Windows installer: "a media driver your computer needs is missing" | Usually a USB 3 port or controller problem: try another port, or a USB 2 port |

## Official documentation

- [Ventoy home](https://www.ventoy.net/en/index.html) · [Download](https://www.ventoy.net/en/download.html) · [Get started](https://www.ventoy.net/en/doc_start.html) · [Linux GUI](https://www.ventoy.net/en/doc_linux_gui.html) · [FAQ](https://www.ventoy.net/en/faq.html)
- [Secure Boot](https://www.ventoy.net/en/doc_secure.html) · [Disk layout](https://www.ventoy.net/en/doc_disk_layout.html) · [Memdisk mode](https://www.ventoy.net/en/doc_memdisk.html) · [Tested images](https://www.ventoy.net/en/isolist.html) · [News and release notes](https://www.ventoy.net/en/doc_news.html)
- [Plugins and `ventoy.json`](https://www.ventoy.net/en/plugin_entry.html) · [VentoyPlugson](https://www.ventoy.net/en/plugin_plugson.html) · [Persistence](https://www.ventoy.net/en/plugin_persistence.html) · [License](https://www.ventoy.net/en/doc_license.html)
- Proxmox: [Prepare installation media](https://pve.proxmox.com/wiki/Prepare_Installation_Media) · Ubuntu: [How to verify your Ubuntu download](https://ubuntu.com/tutorials/how-to-verify-ubuntu)
