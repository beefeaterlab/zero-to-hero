# T11 · VeraCrypt: Encrypted Containers and Drives

> 🚧 **Work in progress.** This guide is a draft under review. Content and steps may still change.

| | |
|---|---|
| **Type** | Toolkit guide · [all Toolkit guides](README.md) |
| **When** | After [0S1](../0%20-%20Trainee/0S1%20Staying%20Safe.md) (disk encryption) and [T1](T1%20KeePassXC%20-%20Your%20Password%20Database.md). Use it for the off-site copy in [0A1](../0%20-%20Trainee/0A1%20Your%20First%20Script%20and%20Your%20First%20Backup.md) and [0X](../0%20-%20Trainee/0X%20Capstone%20-%20Your%20Documented%20Home%20Lab.md) |
| **Time** | 45–60 minutes |
| **You will need** | Your host, KeePassXC (T1), a USB stick you can erase (optional, for Step 6) |

## Why this tool

In 0S1 you turned on disk encryption: BitLocker, FileVault, or encryption during the Ubuntu installation. That protects the **whole disk** of a laptop that is switched off and stolen. It doesn't protect the files you **copy away**: the backup on a USB stick, the lab notes in a cloud folder, the nmap scans (T9), the copy of your SSH keys. Those leave the encrypted disk as plain files.

**VeraCrypt** is free, open source, and works on Windows, macOS and Linux. It creates an **encrypted container**: one ordinary-looking file that you **mount** like a drive. While it's mounted, you work with the files inside as usual, and VeraCrypt encrypts and decrypts every read and write on the fly. When you unmount it, there is only one file full of random-looking data. You can copy it to a USB stick or a cloud drive, and without the password it's useless.

VeraCrypt can also encrypt a whole USB stick or disk partition, and even the system disk of a Windows PC.

### What you will have at the end

- VeraCrypt installed on your host, the download verified.
- A container file `lab-vault.hc` with a strong password stored in KeePassXC.
- Your lab notes and scans copied into it, mounted and unmounted from the window **and** from the command line.
- An encrypted off-site copy for your backups (0A1, 0X).
- A clear idea of when to use VeraCrypt, and when BitLocker, FileVault, LUKS or KeePassXC are the better tool.

---

## Step 1: Install and verify

Download from the official site: [veracrypt.io/en/Downloads.html](https://veracrypt.io/en/Downloads.html). The files are hosted on the project's GitHub releases page, linked from there.

| Host | What to download |
|---|---|
| **Windows** | The **EXE installer** (`VeraCrypt Setup 1.26.xx.exe`). There is also a **Portable** version that runs without installation (more in TaT) |
| **macOS** | First install a FUSE package, which lets programs add file systems: **FUSE-T** (recommended for Apple silicon) or **macFUSE**. Then the matching VeraCrypt `.dmg`: `VeraCrypt_FUSE-T_….dmg` or `VeraCrypt_….dmg` |
| **Ubuntu / Debian** | The `.deb` for your release, for example `veracrypt-1.26.xx-Ubuntu-24.04-amd64.deb`. VeraCrypt isn't in the Ubuntu repositories. A `veracrypt-console-…` package exists for servers without a desktop |

Ubuntu install:

```bash
sudo apt install ./veracrypt-1.26.*-Ubuntu-24.04-amd64.deb
```

The `./` matters: it tells `apt` to install a local file and fetch its dependencies.

**Verify before you install.** An encryption program from a fake download would be the worst possible malware. The download page publishes **SHA256 checksums** and a **PGP signature** (`.sig`) for every file. The checksum check you learned in T3 is the minimum:

```bash
sha256sum veracrypt-1.26.*-Ubuntu-24.04-amd64.deb     # Linux
shasum -a 256 VeraCrypt_FUSE-T_*.dmg                  # macOS
```

```powershell
Get-FileHash '.\VeraCrypt Setup 1.26.xx.exe'          # Windows
```

Compare the result with the checksum file from the same release. The signature check proves that the checksum file itself comes from the developers. With GnuPG installed:

```bash
gpg --import VeraCrypt_PGP_public_key.asc       # the key linked on the download page
gpg --fingerprint 680D16DE                      # compare with the fingerprint on the download page
gpg --verify veracrypt-1.26.*-Ubuntu-24.04-amd64.deb.sig
```

`Good signature from "VeraCrypt Team…"` is what you want. A warning that the key "is not certified with a trusted signature" is normal: it only means you haven't personally signed the key.

## Step 2: Prepare the password in KeePassXC

Do this **before** you create the container. A forgotten VeraCrypt password can't be reset: there is no recovery email and no back door, and that is the point.

In KeePassXC (T1), create an entry in your lab database:

- **Title:** `VeraCrypt lab-vault`
- **Password:** generate a **passphrase** of 5–6 words (the dice icon → **Passphrase**). It's long and still possible to type by hand.
- **Notes:** where the container lives, for example `~/Documents/lab-vault.hc, copy on USB stick "BACKUP-01"`.

> **Why 20 characters or more?** VeraCrypt makes every password guess slow on purpose (the key derivation, see TaT). With a password shorter than 20 characters it forces the slowest setting. A long passphrase is safe **and** lets the container open quickly.

Your KeePassXC database itself must **not** go only into the container: if both are locked behind each other, you can lock yourself out. Keep the separate KeePassXC backup from T1.

## Step 3: Create a container

1. Start VeraCrypt → **Create Volume**.
2. **Create an encrypted file container** → **Next**.
3. **Standard VeraCrypt volume** → **Next**. (Hidden volumes: see TaT.)
4. **Volume Location** → **Select File…** → choose a folder and type a **new** name: `lab-vault.hc`. Don't pick an existing file: VeraCrypt would overwrite it, not encrypt it.
5. **Encryption Options:** keep the defaults (**AES**, and the default hash and key derivation). They are strong and fast; the other choices are for special needs.
6. **Volume Size:** `1 GB`. Enough for notes, scans and configs. Make it bigger if you plan to put VM backups inside (see Step 5).
7. **Volume Password:** copy it from KeePassXC (`Ctrl+C`, then paste). Leave **Use PIM** and **Use keyfiles** off for now.
8. **Large files:** if asked whether you will store files larger than 4 GB, answer honestly. It decides the file system.
9. **Volume Format:** choose the **file system**:

   | File system | Choose it when |
   |---|---|
   | **exFAT** | You want to open the container on Windows, macOS **and** Linux. The usual choice for this guide |
   | **NTFS** | Windows only |
   | **ext4** | Linux only (keeps Linux file permissions) |
   | **FAT** | Very small containers or very old devices. Files are limited to 4 GB |

10. **Move your mouse** randomly inside the window until the bar is full. VeraCrypt mixes this with other random data to create the keys. Then **Format**.

After a few seconds you have `lab-vault.hc`: a 1 GB file that looks like random data from the first byte to the last. Try it:

```bash
file lab-vault.hc                    # "data": no recognisable format
head -c 64 lab-vault.hc | xxd        # random bytes, no header, no "VeraCrypt" text
```

That's by design: nothing in the file even shows that it's a VeraCrypt container.

## Step 4: Mount, use, unmount

1. In the main window select a free **slot** (Windows: a drive letter such as `V:`; macOS and Linux: slot 1).
2. **Select File…** → `lab-vault.hc` → **Mount** → paste the password.
3. The container appears as a drive: `V:` on Windows, `/Volumes/…` on macOS, `/media/veracrypt1` on Linux. Open it in your file manager.

Copy into it what you want to keep private **outside** your host:

- a copy of your Obsidian vault `homelab-notes` (T2),
- your nmap baseline scans (T9),
- a backup copy of your SSH keys (`~/.ssh`, 0L1),
- exported configs of your VMs.

Then **Unmount** (VeraCrypt window → select the slot → **Unmount**). Only after unmounting is everything written and the file safe to copy or move.

> **Always unmount before you unplug a stick, copy the container, or put your computer to sleep.** Pulling out a mounted container is like pulling out a USB stick during a copy: files inside can be damaged.

## Step 5: The command line, for scripts

The same work without the window, so your backup scripts (0A1) can use it.

**Linux and macOS** (`-t` means text mode and must come first):

```bash
mkdir -p ~/vault
veracrypt -t lab-vault.hc ~/vault        # asks for password, PIM, keyfiles: Enter for none
veracrypt -t -l                          # list mounted volumes
ls ~/vault
veracrypt -t -u lab-vault.hc             # unmount (-u is the current form; -d is the old one)
```

On macOS, call it by its full path or add an alias: `/Applications/VeraCrypt.app/Contents/MacOS/VeraCrypt`.

**Windows** (PowerShell):

```powershell
& 'C:\Program Files\VeraCrypt\VeraCrypt.exe' /v C:\Users\you\Documents\lab-vault.hc /l V /q
# ... work with V:\ ...
& 'C:\Program Files\VeraCrypt\VeraCrypt.exe' /u V /q
```

`/v` is the volume, `/l` the drive letter, `/q` "do the job and exit", `/u` unmount. Without a password switch, VeraCrypt asks for it in a small window. That's what you want.

> **Never put the password in a script or on the command line** (`--password`, `/p`). It ends up in your shell history and in the process list, which every user of the computer can read. Let VeraCrypt ask, or read it from KeePassXC at run time.

### Use it for the off-site copy (0A1, 0X)

In 0X you copy your newest backup off the host, encrypted. With VeraCrypt it looks like this:

```bash
veracrypt -t /media/$USER/BACKUP-01/offsite.hc ~/vault       # container on the USB stick
cp ~/backups/latest/*.tar.gz ~/vault/
ls -l ~/vault/
veracrypt -t -u /media/$USER/BACKUP-01/offsite.hc
```

Size the container for this: your backup archives plus room for a few versions. Then do the restore test from 0A1 **from inside the container**: a backup you can't decrypt is not a backup.

## Step 6: Encrypt a whole USB stick (optional)

> ⚠️ **This erases everything on the stick.** Use a spare stick and double-check the device you select.

1. **Create Volume** → **Encrypt a non-system partition/drive** → **Standard VeraCrypt volume**.
2. **Select Device…** → pick the **partition** of your USB stick. Check the size and the name: picking your data disk here destroys it.
3. Choose **Create encrypted volume and format it** (faster than encrypting the data in place, and the stick is empty anyway).
4. Password from KeePassXC (a new entry for the stick), file system **exFAT**, mouse movement, **Format**.
5. Mount it with **Select Device…** instead of **Select File…**.

Know the trade-off:

| | Container file on a normal stick | Whole stick encrypted |
|---|---|---|
| Other computers | See a normal stick with one large file | **Windows offers to format it**, because it looks empty. Never accept |
| Without VeraCrypt installed | You can put the **Portable** version (Windows) next to the container | Unusable |
| Flexibility | The stick also carries normal files | All or nothing |
| What an observer sees | One random-looking file | A random-looking device |

For the course, **a container file is the better choice**. Encrypt a whole drive when it is dedicated to one purpose, such as an off-site backup disk that lives in a drawer.

## Step 7: Keep the container safe

- **Back up the container file itself.** It's one file: if it's damaged, everything inside is lost. Copy it to a second place after every important change (unmounted!).
- **Back up the volume header.** The first part of the container holds the encrypted keys. If those bytes are damaged, the password no longer works. **Tools → Backup Volume Header…** saves a small file; keep it next to your container backups. VeraCrypt also keeps an embedded backup header at the end of every volume, which **Tools → Restore Volume Header** can use.
- **Changing the password doesn't affect old copies.** **Volumes → Change Volume Password** re-encrypts only the header. Copies of the container you made earlier still open with the **old** password. If an old password leaked, create a new container and move the files over.

---

## Which encryption tool for which job

| Need | Use | Why |
|---|---|---|
| A laptop disk, in case the laptop is stolen | **BitLocker** (Windows), **FileVault** (macOS), **LUKS** (Linux, chosen during installation) | Built into the OS, unlocks at login, managed centrally in companies (2S2) |
| Passwords, keys, recovery codes | **KeePassXC** (T1) | Made for secrets: search, auto-type, generator |
| A folder of files you move around: backups, notes, scans | **VeraCrypt** container | Same container on Windows, macOS and Linux, mounts like a drive, files edited in place |
| One archive file sent once | `gpg -c` (0X) or 7-Zip with AES-256 | No mounting needed. But to change one file you unpack everything |
| A Linux server's data disk | **LUKS** (`cryptsetup`) | The Linux standard, unlocks at boot, supported by every distribution (Level 1) |

At work, use what your company provides. On a company laptop, encryption is usually managed centrally (BitLocker with recovery keys in Intune or Active Directory, 2S2), and installing VeraCrypt yourself may be against policy. Ask first.

---

## Check that it works

- [ ] VeraCrypt is installed, and you checked the SHA256 checksum (and ideally the PGP signature) of the download.
- [ ] The container password is in KeePassXC, with a note where the container lives.
- [ ] `lab-vault.hc` exists, and `file` or `xxd` shows only random data.
- [ ] You mounted it from the window and from the command line, copied files in, and unmounted it.
- [ ] You have an off-site container on a USB stick (or cloud folder) with a backup inside, and you restored one file from it.
- [ ] You saved a header backup and a copy of the container in a second place.

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| **Favorites → Add Mounted Volume to Favorites** | Remembers container and slot. Then **Favorites → Mount Favorite Volumes** opens everything in one go |
| **Settings → Preferences → Auto-Unmount** | Unmounts automatically after inactivity, on logoff, on screen lock or when entering power saving. Turn on at least "on screen lock" for a laptop |
| **Settings → Hot Keys** (Windows) | A key combination to unmount everything at once, for example when you leave your desk |
| **Portable mode** (Windows) | `VeraCrypt.Portable.….exe` extracts to a folder you put on the USB stick next to the container. Needs admin rights to run, because it loads a driver |
| **Keyfiles** | Something you **have** in addition to the password you **know**: any file (or a hardware token) that must be present to mount. Lose the keyfile and the container is lost, so back it up like a key |
| **PIM** (Personal Iterations Multiplier) | Controls how slow each password guess is. Leave it empty (default). A higher PIM makes guessing harder and mounting slower; a lower one is only allowed with passwords of 20+ characters |
| **Mount read-only** (**Mount Options → Mount volume as read-only**, or `-m ro`) | Look at an old backup without any risk of changing it |
| **Backup tools and timestamps** | By default VeraCrypt keeps the container's "modified" time unchanged. Tools that skip files with the same size and date, such as `rsync` without `-c`, may then **not copy your changes**. Use `rsync -c`, or turn off **Preferences → Preserve modification timestamp of file containers** |
| **Containers in cloud folders** | Works, but every change means the cloud client uploads the changed parts, or the whole file. Never mount the same container on two computers at once: the copies conflict and the file can be damaged |
| **Hidden volume** | A second, secret volume inside the free space of a normal one, opened with a different password. It exists for situations where someone forces you to reveal a password. Interesting, but not needed for a lab: read the official precautions first |

### Fun facts

- **VeraCrypt is the successor of TrueCrypt.** In May 2014 the anonymous TrueCrypt developers suddenly ended the project, with a message on their website saying it "is not secure" and recommending BitLocker. Nobody ever fully explained why. VeraCrypt had already forked the code in 2013 and fixed its weaknesses. It removed support for opening old TrueCrypt volumes in version 1.26.7 (2023).
- **The file reveals nothing.** A VeraCrypt volume has no signature, no "magic bytes", no plain header. Without the password, a container can't be told apart from a file of random data.
- **Slow on purpose.** Opening a container takes a second or two because VeraCrypt runs the password through a deliberately expensive function (Argon2id or PBKDF2 with hundreds of thousands of rounds). You wait once; an attacker who tries billions of passwords waits billions of times.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "How do you protect backups that leave the building?" | "They're encrypted before they leave. In my lab the off-site copy goes into a VeraCrypt container on a USB stick, with the password in KeePassXC, and I test the restore from inside the container. In a company I'd use the backup software's own encryption with keys kept separately." |
| "What's the difference between BitLocker and VeraCrypt?" | "BitLocker encrypts a Windows disk and is managed centrally, with recovery keys in AD or Intune: that's what I'd use for company laptops. VeraCrypt is cross-platform and good for containers and removable drives you move between systems. I use it for my lab backups." |
| "A user forgot the password of their encrypted USB stick. What do you do?" | "If it's a personal VeraCrypt volume without a recovery copy of the password, the data is gone: there is no back door. That's why company removable media should use managed encryption with recovery keys, such as BitLocker To Go, and why I keep my own passwords in a password manager." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| `Incorrect password or not a VeraCrypt volume` | Wrong password (keyboard layout, Caps Lock: paste it from KeePassXC), wrong PIM, missing keyfile, or a damaged header. If you're sure of the password: **Tools → Restore Volume Header** with your header backup or the embedded backup |
| Mounting takes very long | A high PIM, or a short password that forces the slowest setting. With a 20+ character passphrase, an empty PIM is fine |
| Windows: "You need to format the disk" when you plug in the stick | The stick is a whole-device VeraCrypt volume. Click **Cancel**, never Format. Mount it in VeraCrypt with **Select Device** |
| macOS: "FUSE not found" or the volume doesn't appear | FUSE-T or macFUSE is missing, or doesn't match the VeraCrypt build you installed. macFUSE also needs the system extension allowed in **System Settings → Privacy & Security** |
| Linux: `veracrypt: command not found` after downloading | The `.deb` isn't installed yet: `sudo apt install ./veracrypt-….deb` (with `./`) |
| Can't unmount: "volume contains files or folders being used" | A terminal is `cd`'d into it, or a program has a file open. Close them; use **Force Unmount** only as a last resort, after saving everything |
| Changes in the container don't reach the backup disk | The timestamp tip above: use `rsync -c` or turn off **Preserve modification timestamp** |
| A file larger than 4 GB won't copy into the container | The container uses **FAT**. Create a new one with **exFAT** and move the files over |

## Official documentation

- [Downloads](https://veracrypt.io/en/Downloads.html) · [Documentation index](https://veracrypt.io/en/Documentation.html) · [Beginner's Tutorial](https://veracrypt.io/en/Beginner%27s%20Tutorial.html) · [Digital Signatures](https://veracrypt.io/en/Digital%20Signatures.html)
- [Command Line Usage for Linux and macOS](https://veracrypt.io/en/Command%20Line%20Usage%20for%20Unix.html) · [Command Line Usage for Windows](https://veracrypt.io/en/Command%20Line%20Usage%20for%20Windows.html) · [Portable Mode](https://veracrypt.io/en/Portable%20Mode.html) · [Hot Keys](https://veracrypt.io/en/Hot%20Keys.html)
- [Keyfiles](https://veracrypt.io/en/Keyfiles%20in%20VeraCrypt.html) · [PIM](https://veracrypt.io/en/Personal%20Iterations%20Multiplier%20%28PIM%29.html) · [Key Derivation Algorithms](https://veracrypt.io/en/Key%20Derivation%20Algorithms.html) · [Encryption Algorithms](https://veracrypt.io/en/Encryption%20Algorithms.html)
- [Security Requirements and Precautions](https://veracrypt.io/en/Security%20Requirements%20and%20Precautions.html) · [How to Back Up Securely](https://veracrypt.io/en/How%20to%20Back%20Up%20Securely.html) · [Volume Clones](https://veracrypt.io/en/Volume%20Clones.html) · [Sharing over Network](https://veracrypt.io/en/Sharing%20over%20Network.html)
- [Hidden Volume](https://veracrypt.io/en/Hidden%20Volume.html) · [Plausible Deniability](https://veracrypt.io/en/Plausible%20Deniability.html) · [Troubleshooting](https://veracrypt.io/en/Troubleshooting.html) · [Known Issues and Limitations](https://veracrypt.io/en/Issues%20and%20Limitations.html)
