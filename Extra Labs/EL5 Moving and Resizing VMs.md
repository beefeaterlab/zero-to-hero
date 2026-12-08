# EL5 · Moving and Resizing VMs: Disks, Exports and a New Computer

> 🚧 **Work in progress.** This lab is a draft under review. Content, commands and tasks may still change.

| | |
|---|---|
| **Type** | Extra lab (optional) · [all extra labs](README.md) |
| **Best time** | When you need it, or after [0A1](../0%20-%20Trainee/0A1%20Your%20First%20Script%20and%20Your%20First%20Backup.md) to finish your backup plan |
| **Time** | 2–3 hours |
| **You will need** | A lab VM (preferably a clone from [EL4](EL4%20Templates%20and%20Linked%20Clones.md), or `lab-ubu-02` from 0X), an external drive or 30 GB free space |

## The problem

Three things happen to every home lab sooner or later:

1. A VM's disk is **full**: `No space left on device`, updates fail.
2. The **host's** disk is full, because virtual disks only grow, even after you delete files inside them.
3. You get a **new computer**, or want a copy of the lab on a USB drive.

Each one has a right way and several ways to lose data. This lab practises the right ones on a VM you can afford to break.

### What you will have at the end

- A VM disk **grown** from 25 to 35 GB, with the extra space usable inside Ubuntu.
- A VM disk **compacted**, with the space returned to the host.
- A VM **exported** to an `.ova` file and **imported** back as a new VM.
- A VM folder **moved** to another place on the host.
- A section in your backup plan: what to do with whole VMs.

---

## How it works

### Two layers of "disk size"

A VM's disk has **two** sizes, and when it's full you must fix both:

| Layer | What it is | Tool |
|---|---|---|
| **The virtual disk** (`.vdi`) | The size of the "hardware" disk the VM sees | `VBoxManage modifymedium --resize`, or the Media tool |
| **Inside the guest** | Partitions, LVM volumes and file systems on that disk | `growpart`, `pvresize`, `lvextend`, `resize2fs` on Linux; Disk Management on Windows |

Growing the virtual disk alone changes nothing inside: the VM sees a bigger disk with empty space at the end.

Ubuntu Server's default installation uses **LVM**: the partition holds a *physical volume*, inside it a *volume group* `ubuntu-vg`, and in it a *logical volume* `ubuntu-lv` with your root file system. The installer often uses only **half** of the space for `ubuntu-lv`. Check first: the space may already be there.

### Why virtual disks only grow

A dynamically allocated `.vdi` grows when the guest writes new data. When the guest **deletes** files, it only marks those blocks as free in its own file system; the host can't see that, so the `.vdi` stays big. To shrink it: fill the free space inside the guest with **zeros**, then let VirtualBox drop the zero blocks with `--compact`.

### Moving a VM: three ways

| Way | When | What you get |
|---|---|---|
| **Machine → Move** (or `VBoxManage movevm`) | Another folder or disk on the **same** host | Same VM, new place. VirtualBox updates all paths |
| **Export / Import an appliance (`.ova`)** | **Another** computer, another VirtualBox version, or archiving | A single file with the VM's settings and compressed disks. Snapshots are not included (only the current state) |
| **Copy the whole VM folder**, then **Machine → Add** | Another computer, with snapshots | Exact copy. Works if both use VirtualBox 7.x, and the VM is **powered off** (not saved) |

---

## Steps

Take a snapshot of the VM you use, then **delete that snapshot** before Step 1. Resizing and compacting work on the disk's current state; snapshots make them complicated. That's the first lesson: **resize before taking snapshots, or remove them first**. Make a backup copy of the VM folder if it matters.

### Step 1: See the current state

Inside the VM:

```bash
df -h /                     # how full is the root file system
lsblk                       # disks, partitions, LVM volumes
sudo vgs                    # VFree: unused space in the volume group
```

If `VFree` is several GB, you can skip Step 2 and go to Step 3, part 3 (`lvextend`).

### Step 2: Grow the virtual disk (on the host)

Shut the VM down. Then:

```bash
VBoxManage showvminfo lab-ubu-02 --machinereadable | grep -i '\.vdi'    # find the disk path
VBoxManage modifymedium disk "/path/to/lab-ubu-02.vdi" --resize 35840   # new size in MB (35 GB)
```

Or **File → Tools → Media** → select the disk → **Size** slider → **Apply**.

You can only grow, never shrink, this way. Linked clones: resize the clone's own (differencing) disk, as shown in the VM's **Storage** settings.

### Step 3: Use the new space (inside Ubuntu)

Start the VM and run, one by one, reading each output:

```bash
lsblk                                         # sda is now 35G, but sda3 is still the old size
sudo growpart /dev/sda 3                       # 1. grow partition 3 to the end of the disk
sudo pvresize /dev/sda3                        # 2. tell LVM the physical volume is bigger
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv   # 3. grow the volume AND its file system (-r)
df -h /                                        # done: more free space
```

Your partition number and names may differ: read `lsblk` carefully. The `-r` option of `lvextend` runs `resize2fs` for you. All of this works **online**, while the system runs.

On **Windows**: **Disk Management** (`diskmgmt.msc`) → right-click `C:` → **Extend Volume**. If the Recovery partition sits after `C:`, Windows can't extend it directly; that's a known problem with a documented Microsoft procedure, beyond this lab.

### Step 4: Compact a disk (give space back to the host)

1. On the host, note the `.vdi` file size.
2. Inside the VM, create and delete some data: `dd if=/dev/urandom of=~/big.bin bs=1M count=2000 && rm ~/big.bin`. On the host, the `.vdi` has grown by 2 GB.
3. Fill the free space with zeros and delete the file (inside the VM):

   ```bash
   sudo dd if=/dev/zero of=/zero.fill bs=1M status=progress || true   # stops with "No space left": that's expected
   sudo rm /zero.fill && sync
   sudo poweroff
   ```

   Do it only on a VM you have under control: while the file exists, the disk is 100% full.

4. On the host:

   ```bash
   VBoxManage modifymedium disk "/path/to/lab-ubu-02.vdi" --compact
   ```

5. Compare the file size with step 1.

On a **Windows** guest, use Microsoft's **SDelete** tool (`sdelete -z C:`) instead of `dd`, then compact the same way. **Compact works only on `.vdi` files**, and not on a disk with snapshots on top of it.

### Step 5: Export and import an appliance

Export, with the VM powered off:

```bash
VBoxManage export lab-ubu-02 --output ~/lab-ubu-02.ova --vsys 0 --description "Lab server, exported $(date +%F)"
```

Or **File → Export Appliance**. Choose **Open Virtualization Format 2.0**, **MAC Address Policy: Strip all network adapter MAC addresses**.

Import it as a **new** VM, next to the original:

```bash
VBoxManage import ~/lab-ubu-02.ova --dry-run                                   # shows what will be created
VBoxManage import ~/lab-ubu-02.ova --vsys 0 --vmname lab-ubu-02-copy
```

Or **File → Import Appliance**. Before starting the copy, **disable its Host-only adapter** or change the IP inside it, so it doesn't clash with the original. Start it, check it works, then delete the copy.

### Step 6: Move a VM folder

Choose a new place (another disk, or just another folder), shut down the VM, and:

```bash
VBoxManage movevm lab-ubu-02 --type basic --folder "/new/place"
```

Or **right-click the VM → Move**. Then start it from its new place. To move **all future** VMs too: **File → Preferences → General → Default Machine Folder**.

### Step 7: Add it to your backup plan

In your 0A1 backup plan, add a section "Whole VMs":

| Item | What | How often | Where |
|---|---|---|---|
| Lab VMs | `.ova` export of each VM you'd hate to rebuild | After big changes, or monthly | External drive |
| Templates | `.ova` of `tpl-ubu-2404` | After each template update | External drive |
| Rebuild instead | VMs you can rebuild from your runbook (0X) in under an hour | Not backed up | — |

---

## Check that it works

- [ ] `df -h /` inside the VM shows the bigger file system.
- [ ] The `.vdi` file is smaller after compacting than before the zero fill.
- [ ] You have an `.ova` file and successfully imported it as a second VM, then deleted the copy.
- [ ] The VM runs from its new folder.
- [ ] Your backup plan has the "Whole VMs" section.

## Break it on purpose

1. **Grow only one layer.** Grow the virtual disk by 5 GB again, but skip Step 3. Inside the VM, fill the disk: `fallocate -l 50G ~/fill.bin`. What error do you get? Use `lsblk` and `df -h` to show where the unused space is. Fix it with Step 3, then delete the file.
2. **Compact with a snapshot.** Take a snapshot, then try `--compact` on the original `.vdi`. Read the error. Delete the snapshot and try again.
3. **Two copies on one network.** Import the `.ova` again, and start it **with** the Host-only adapter and the same static IP as the original. Ping the address from the host, and SSH to it a few times. What happens, and why? (Hint: ARP, from 0N1.)

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| `VBoxManage list hdds` | Every disk VirtualBox knows: path, size on disk, state, parent (for differencing disks) |
| `VBoxManage showmediuminfo disk FILE.vdi` | Logical size versus actual size on the host |
| `VBoxManage clonemedium disk A.vdi B.vmdk --format VMDK` | Converts a disk to VMware's format (Proxmox can import VMDK and QCOW2 too) |
| `sudo fstrim -av` in the guest, with **Solid-state Drive** and **Discard** ticked on the VM's disk | Lets the guest tell VirtualBox about freed space automatically, so disks shrink without the zero fill. Experimental; try it on a clone |
| `VBoxManage import … --options keepallmacs` | Keeps the MACs, for a true move instead of a copy |
| An `.ova` is just a `tar` file | `tar -tvf lab-ubu-02.ova` lists the `.ovf` description, the disk and a manifest with checksums |

### Fun facts

- **OVF is an industry standard,** published by the DMTF in 2009 and supported by VMware, VirtualBox and others. An `.ova` from VirtualBox can often be imported into VMware or Proxmox.
- **The `.ovf` file is plain XML.** Open it from the `.ova` with `tar -xf` and read it: you'll see your VM's memory, CPUs and disks in text.
- **Disks in clouds work the same way.** In Azure and AWS you also grow the managed disk first, and then extend the partition and file system inside the VM.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "A Linux VM is out of disk space. What do you do?" | "First, what filled it: `df -h` and `du` to find it, maybe old logs or packages. If it really needs more space: grow the virtual disk on the hypervisor, then inside the VM `growpart`, `pvresize` and `lvextend -r` for LVM. I've practised it on my lab server, and learned that snapshots must be dealt with first." |
| "How do you move a VM to another host?" | "Within one hypervisor family, the built-in move or migration. Between systems, an OVF/OVA export and import: I've exported my lab VMs to OVA as part of my backup plan and tested the import, including avoiding IP conflicts with the original." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| `VBOX_E_NOT_SUPPORTED` on resize or compact | The disk is not `.vdi`/`.vhd`, or it is **fixed size**. Clone it to a dynamic `.vdi` with `clonemedium`, then try again |
| Resize does nothing on a VM with snapshots | The VM uses the newest differencing disk, not the base. Delete snapshots first |
| `growpart`: *NOCHANGE: partition 3 is size … it cannot be grown* | The virtual disk didn't grow (check `lsblk`), or there's another partition after it |
| `lvextend`: *Insufficient free space* | `pvresize` was skipped, or `VFree` is 0 |
| Compact didn't shrink the file | The free space wasn't zeroed, or a snapshot exists. Repeat the zero fill, check `VBoxManage list hdds` for children |
| Import fails: *Appliance read failed* or checksum error | The file is incomplete (copy interrupted). Copy it again; `sha256sum` both sides |
| Moved VM shows **inaccessible** | You moved the folder with a file manager, not with **Move**. Remove the entry (not the files), then **Machine → Add** the `.vbox` file |
| The imported VM has no network inside Ubuntu | New MACs and Netplan matched the old ones, or the adapter names changed. Check `ip -br a` and the Netplan file |

## Official documentation

- VirtualBox manual: [Virtual Media Manager](https://www.virtualbox.org/manual/topics/storage.html#ct_virtual-media-manager) · [Cloning disk images](https://www.virtualbox.org/manual/topics/storage.html#cloningvdis) · [Disk image files](https://www.virtualbox.org/manual/topics/storage.html#vdidetails) · [Importing and exporting VMs (OVF)](https://www.virtualbox.org/manual/topics/working-with-vms.html#ovf) · [Compacting disks](https://www.virtualbox.org/manual/topics/Troubleshooting.html#ts-virtual-disk-compacting)
- [`VBoxManage modifymedium`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-modifymedium) · [`export`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-export) · [`import`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-import)
- Ubuntu: [`growpart(1)`](https://manpages.ubuntu.com/manpages/noble/en/man1/growpart.1.html) · [`lvextend(8)`](https://manpages.ubuntu.com/manpages/noble/en/man8/lvextend.8.html)
- Microsoft: [SDelete](https://learn.microsoft.com/sysinternals/downloads/sdelete)
