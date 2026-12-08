# EL4 · Templates and Linked Clones: A New VM in Two Minutes

> 🚧 **Work in progress.** This lab is a draft under review. Content, commands and tasks may still change.

| | |
|---|---|
| **Type** | Extra lab (optional) · [all extra labs](README.md) |
| **Best time** | After [0L1](../0%20-%20Trainee/0L1%20Linux%20Basics.md); very useful before EL6, EL7 and Level 1 |
| **Time** | 2–3 hours |
| **You will need** | 15 GB of free disk space, the Ubuntu Server ISO, and (optional) the Windows 11 evaluation ISO from 0C1 |

## The problem

Every new Ubuntu VM takes 30–60 minutes: install, updates, user, SSH, your favourite tools. In companies nobody installs servers like that. They keep a prepared **template** (a "golden image"), and every new server is a copy of it, ready in minutes. You'll learn the same thing here, and Level 1 does it again on Proxmox.

### What you will have at the end

- **`tpl-ubu-2404`**: an Ubuntu Server template, prepared and **generalized** so every copy gets its own identity.
- A **linked clone** from it, `lab-ubu-03`, running at `192.168.56.13` in about two minutes.
- A short script that creates a new clone with one command.
- (Optional) A generalized Windows 11 template made with **Sysprep**.

---

## How it works

### Full clones and linked clones

| | Full clone | Linked clone |
|---|---|---|
| What is copied | The whole virtual disk | Nothing: the clone gets a small **differencing disk** that stores only its own changes. It reads unchanged data from the template's snapshot |
| Speed to create | Minutes (copies GBs) | Seconds |
| Disk space | As much as the original | A few hundred MB at first, growing with changes |
| Independent? | Yes: you can delete the original | **No**: the template and its snapshot must stay. VirtualBox won't let you delete them while clones use them |
| Good for | A VM you keep for years, or move to another computer | Lab VMs, tests, many similar servers |

A linked clone is always made from a **snapshot** of the template. VirtualBox takes one automatically if you clone the current state, but it's cleaner to make one yourself, called `base`.

### Why "generalize" a template

An installed system has things that must be **unique per machine**. If you clone without cleaning them, every clone has the same:

| Item | Problem if duplicated | Where |
|---|---|---|
| **Machine ID** | Two VMs ask DHCP for an address with the same identity and get the **same IP**; logs and monitoring mix them up | `/etc/machine-id` |
| **SSH host keys** | Every server has the same identity; SSH clients can't tell them apart, and one stolen key opens all | `/etc/ssh/ssh_host_*` |
| **Host name** | Confusing; some services refuse to work | `/etc/hostname` |
| **Static IP** | Address conflict on the network | Netplan files in `/etc/netplan/` |
| **Windows SID and device identity** | Problems with domains (lesson 1I1), activation and management tools | Windows: solved by **Sysprep** |

VirtualBox gives each clone **new MAC addresses** by default. The rest is your job.

---

## Steps

### Step 1: Build the template VM

Create a new VM, as in 0C1, with these differences:

| Setting | Value |
|---|---|
| Name | `tpl-ubu-2404` |
| Memory / CPU | 1024 MB / 1 vCPU (clones can be resized later) |
| Disk | 25 GB, dynamically allocated |
| Adapter 1 | NAT |
| Adapter 2 | Host-only, `vboxnet0` / `VirtualBox Host-Only Ethernet Adapter` |
| Installation | Ubuntu Server 24.04, with **Install OpenSSH server** |

During installation, leave networking on **DHCP** for both adapters. Use your normal lab user name, with a password.

After the first boot, log in and prepare everything every lab server should have:

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y htop tree curl rsync vim bash-completion
sudo timedatectl set-timezone Europe/London      # your time zone: timedatectl list-timezones
```

Add your SSH public key from the host (as in 0L1), so that clones accept it right away:

```bash
# on the host, with the VM's DHCP address from `ip -br a` inside the VM
ssh-copy-id youruser@192.168.56.1xx
```

### Step 2: Generalize it

**First, a one-time service for SSH host keys.** Each clone needs new SSH host keys on its first boot. On Ubuntu 24.04, `ssh.service` doesn't create them by itself, so add this small service:

```bash
sudo tee /etc/systemd/system/regen-ssh-keys.service > /dev/null <<'EOF'
[Unit]
Description=Generate SSH host keys if missing
Before=ssh.service
ConditionPathExistsGlob=!/etc/ssh/ssh_host_*_key

[Service]
Type=oneshot
ExecStart=/usr/bin/ssh-keygen -A

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl enable regen-ssh-keys.service
```

`ConditionPathExistsGlob=!` means "only run when no host keys exist", so on every later boot it does nothing.

**Then clean the identity** and shut down. Run this as the **last** thing in the VM:

```bash
sudo apt clean                                   # remove downloaded packages
sudo truncate -s 0 /etc/machine-id               # empty, NOT deleted: systemd creates a new ID at next boot
sudo rm -f /var/lib/dbus/machine-id && sudo ln -s /etc/machine-id /var/lib/dbus/machine-id
sudo rm -f /etc/ssh/ssh_host_*                   # host keys: the service above recreates them on first boot
sudo cloud-init clean --logs 2>/dev/null || true # if cloud-init is installed, forget the old instance
history -c && cat /dev/null > ~/.bash_history
sudo poweroff
```

### Step 3: Snapshot and protect the template

On the host:

```bash
VBoxManage snapshot tpl-ubu-2404 take base --description "Ubuntu 24.04, updated $(date +%F), generalized"
VBoxManage modifyvm tpl-ubu-2404 --groups "/templates"
```

From now on, **never start the template** except to update it (Step 7). Write that in its description: **Settings → General → Description**.

### Step 4: Create a linked clone

In the GUI: right-click `tpl-ubu-2404` → **Clone** → name `lab-ubu-03`, **MAC Address Policy: Generate new MAC addresses for all network adapters** → **Linked Clone** → choose the snapshot `base`.

The same with one command:

```bash
VBoxManage clonevm tpl-ubu-2404 --snapshot base --options link --name lab-ubu-03 --register
VBoxManage modifyvm lab-ubu-03 --groups "/lab"
VBoxManage startvm lab-ubu-03 --type headless
```

Look at the time it took, and at the clone's folder size.

### Step 5: Give the clone its identity

Find its DHCP address (VirtualBox window, or `VBoxManage guestproperty enumerate lab-ubu-03` if Guest Additions are installed), log in over SSH, and:

```bash
sudo hostnamectl set-hostname lab-ubu-03
cat /etc/machine-id                    # a new, unique value
ls /etc/ssh/ssh_host_*                 # new keys were generated
```

Set the static address `192.168.56.13/24` on the Host-only adapter with Netplan, as you did for `lab-ubu-01` in 0L1, then `sudo netplan apply` and reconnect to the new address. Add `lab-ubu-03` to your lab README's IP table.

### Step 6: Script it

Save as `new-vm.sh` on a Linux or macOS host (Windows hosts: write the same four `VBoxManage` lines in a `.ps1`):

```bash
#!/usr/bin/env bash
# new-vm.sh NAME: create a linked clone of the Ubuntu template and start it headless.
set -euo pipefail
NAME="${1:?Usage: new-vm.sh NAME}"
TEMPLATE=tpl-ubu-2404
SNAPSHOT=base

VBoxManage clonevm "$TEMPLATE" --snapshot "$SNAPSHOT" --options link --name "$NAME" --register
VBoxManage modifyvm "$NAME" --groups "/lab" --description "Linked clone of $TEMPLATE/$SNAPSHOT, $(date +%F)"
VBoxManage startvm "$NAME" --type headless
echo "$NAME started. Log in through the VM window or its DHCP address, then set host name and IP."
```

### Step 7: Update the template later

Templates get old. Every month or two:

1. Clone the template to a **full** clone or start it directly (no linked clones depend on its *current state*, only on the snapshot `base`).
2. Update, then **generalize again** (Step 2).
3. Take a new snapshot, named with the date (`base-2026-12`), and use it for new clones. Old clones keep working on the old snapshot.

In Level 1 you'll automate the identity part with **cloud-init**, which Proxmox and every cloud provider use.

### Optional Step 8: A Windows 11 template with Sysprep

1. Create `tpl-win-11` from the Windows 11 evaluation ISO as in 0C1, install updates and the Guest Additions. Don't create extra users or join anything.
2. Run as admin inside the VM: `C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown`.
3. When it powers off, take the snapshot `base`. Each linked clone starts with the Windows setup questions (region, user), and gets a new identity.

Sysprep may fail if the VM has Microsoft Store app updates installed for one user. The error is written to `C:\Windows\System32\Sysprep\Panther\setupact.log`. The usual fix is to start again from a fresh install and run Sysprep **before** signing in to the Store. Remember: the evaluation still expires on its date, clone or not.

---

## Check that it works

- [ ] `tpl-ubu-2404` has a snapshot `base`, is in the group `/templates`, and is powered off.
- [ ] `lab-ubu-03` was created in under a minute, boots, and answers on `192.168.56.13`.
- [ ] `/etc/machine-id` and the SSH host key fingerprints (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`) on `lab-ubu-03` differ from those on a second clone.
- [ ] `new-vm.sh lab-ubu-04` makes another working clone. Delete it afterwards (**Remove → Delete all files**).

## Break it on purpose

1. **Clone without generalizing.** Take a snapshot `dirty` of the template **before** Step 2 (or start a clone and make a snapshot of it), make two linked clones from it, and start both. Compare `/etc/machine-id` and the DHCP addresses they got from the Host-only network. Explain what you see. Then delete them.
2. **Try to delete the template.** Right-click `tpl-ubu-2404` → **Remove**. What does VirtualBox say, and why?
3. **Same SSH host keys.** Connect to both dirty clones from the host. Does SSH warn you? Why is that dangerous on a real network?

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| `VBoxManage showvminfo lab-ubu-03 \| grep -iE 'snapshot\|\.vdi'` | Shows the differencing disk and which snapshot it hangs from |
| **File → Tools → Media** | The tree of disks: the template's disk, with each clone's differencing disk under it |
| `--options link,keepallmacs` | Keeps the template's MACs. Almost never what you want: use only for a replacement VM |
| `VBoxManage clonevm … --mode all` | A full clone with all snapshots, for archiving |
| Template naming: `tpl-<os>-<version>` | Templates sort together and are never confused with lab VMs |
| `sudo virt-sysprep` | A Linux tool that generalizes images automatically. Not in the course, but you'll meet it at work |

### Fun facts

- **"Golden image" is a real job term.** Teams in companies own and patch golden images every month, and every new server, desktop or cloud VM starts from one.
- **A linked clone is a snapshot in disguise.** Its disk is just a differencing image, the same kind of file VirtualBox uses for snapshots.
- **The machine ID is only 32 hexadecimal characters,** a 128-bit random number. The chance that two real machines get the same one is so small that the only way to see a duplicate is cloning without cleaning.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "How would you deploy ten new Linux servers?" | "From a template, not by hand. In my lab I built a generalized Ubuntu template: updated, with my tools and SSH key, machine ID and SSH host keys cleaned. A linked clone was ready in under a minute, and a small script made it one command. At work I'd use the same idea with Proxmox templates and cloud-init." |
| "What goes wrong if you clone a VM without preparing it?" | "Duplicate identities: same machine ID, so DHCP can hand out the same IP; same SSH host keys; same host name. On Windows the fix is Sysprep. I tested it in my lab and saw two clones fight over one IP address." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| Both clones get the same Host-only IP | The machine ID wasn't emptied before the snapshot. Fix the template (Step 2), take a new snapshot, recreate the clones. For an existing clone: `sudo truncate -s 0 /etc/machine-id`, `sudo systemd-machine-id-setup`, reboot |
| `ssh: Connection refused` on a new clone | No SSH host keys: the one-time service is missing or failed (`systemctl status regen-ssh-keys`). Fix now with `sudo ssh-keygen -A && sudo systemctl restart ssh` |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` | You reused an IP with a new clone, and its keys differ (that's correct). Remove the old entry: `ssh-keygen -R 192.168.56.13` |
| `clonevm` fails: snapshot not found | The snapshot name is case-sensitive. `VBoxManage snapshot tpl-ubu-2404 list` |
| Cannot delete the template or its snapshot | Linked clones still use it. Delete the clones first, or turn a clone into a full one: clone it again with **Full Clone** |
| The clone has no network | The MAC policy kept old MACs and Netplan matches by MAC, or the adapter names changed. Check `ip -br a` and the Netplan file |
| Sysprep: `Sysprep was not able to validate your Windows installation` | See `setupact.log`. Usually a Store app updated for one user; start from a fresh install |

## Official documentation

- VirtualBox manual: [Cloning virtual machines](https://www.virtualbox.org/manual/topics/working-with-vms.html#clone) · [Differencing images](https://www.virtualbox.org/manual/topics/storage.html#diffimages) · [Snapshots](https://www.virtualbox.org/manual/topics/working-with-vms.html#ct_snapshots) · [VM groups](https://www.virtualbox.org/manual/topics/working-with-vms.html#gui-vmgroups)
- [`VBoxManage clonevm`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-clonevm) · [`VBoxManage snapshot`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-snapshot)
- Ubuntu: [`machine-id(5)`](https://manpages.ubuntu.com/manpages/noble/en/man5/machine-id.5.html) · [`hostnamectl(1)`](https://manpages.ubuntu.com/manpages/noble/en/man1/hostnamectl.1.html) · [cloud-init documentation](https://cloudinit.readthedocs.io/en/latest/)
- Microsoft: [Sysprep: generalize a Windows installation](https://learn.microsoft.com/windows-hardware/manufacture/desktop/sysprep--generalize--a-windows-installation)
