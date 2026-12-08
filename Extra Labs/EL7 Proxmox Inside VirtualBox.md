# EL7 · Proxmox Inside VirtualBox: A Hypervisor in a Hypervisor

> 🚧 **Work in progress.** This lab is a draft under review. Content, commands and tasks may still change.

| | |
|---|---|
| **Type** | Extra lab (optional) · [all extra labs](README.md) |
| **Best time** | Before lesson 1C1, if you have no spare PC for Proxmox |
| **Time** | 3–4 hours |
| **You will need** | A host with **16 GB of RAM** or more, 80 GB of free disk space (SSD), an Intel or AMD CPU. Not possible on Apple silicon Macs |

## The problem

Level 1 moves the lab from VirtualBox to **Proxmox VE**, a real Type 1 hypervisor like the ones used in companies. The best way is a spare PC. If you don't have one, you can run Proxmox **as a VM inside VirtualBox**, and Proxmox's own VMs and containers inside it. This is called **nested virtualization**. It's slower than real hardware, but everything you learn in the web interface is the same.

### What you will have at the end

- **`pve-lab-01`**: Proxmox VE running in VirtualBox, with its web interface open in your host's browser.
- A **container** (LXC) and a small **VM** running **inside** Proxmox, both with internet access.
- An understanding of what's real and what's simulated, so you know which problems come from nesting and which from Proxmox.

```
Your host (Windows / Linux / macOS on Intel or AMD)
└── VirtualBox
    └── pve-lab-01  (Proxmox VE, 10.0.3.10, NAT Network "pve-net")
        ├── CT 100: Debian container        10.0.3.1xx (DHCP)
        └── VM 101: small Linux VM          10.0.3.1xx (DHCP)
```

---

## How it works

### Nested virtualization

Normally, VirtualBox gives its VMs a virtual CPU **without** the virtualization extensions (VT-x / AMD-V). With **Nested VT-x/AMD-V** turned on, the VM's CPU has them too, so Proxmox can use KVM to run its own VMs at reasonable speed.

**Requirements:**

- An Intel or AMD x86-64 host CPU with virtualization enabled in the firmware.
- VirtualBox must use the CPU directly. **On Windows hosts, the Windows hypervisor must be off** (no green turtle, see [EL1](EL1%20When%20VirtualBox%20Fails.md)): through Hyper-V, nested virtualization isn't available.
- Apple silicon Macs can't do it: Proxmox needs an x86-64 CPU.

**Containers don't need it.** LXC containers share the Proxmox kernel and aren't VMs, so they work even if nested virtualization doesn't. Only Proxmox **VMs** need it.

### The network problem, and the solution

A Proxmox host puts its VMs on a **bridge** (`vmbr0`): each VM appears on the network with **its own MAC address**. But VirtualBox's adapters normally accept only frames for the VM's own MAC, and drop the rest. Two settings fix it:

| Setting | Why |
|---|---|
| **NAT Network** instead of plain NAT | Plain NAT gives one VM one private network. A NAT Network is a real small network with its own DHCP server, which can serve many machines, including the ones inside Proxmox |
| **Promiscuous mode: Allow All** on Proxmox's adapter | Lets frames for the nested VMs' MAC addresses through |

You reach the Proxmox web interface from your host through a **port forward** on the NAT Network.

---

## Steps

### Step 1: Download Proxmox VE

Get the latest **Proxmox VE ISO Installer** from the official [Proxmox downloads page](https://www.proxmox.com/en/downloads), and check its SHA256 checksum, as you did for Ubuntu in 0C1.

### Step 2: Create the NAT Network

On the host:

```bash
VBoxManage natnetwork add --netname pve-net --network "10.0.3.0/24" --enable --dhcp on
VBoxManage dhcpserver modify --network=pve-net --lower-ip=10.0.3.100 --upper-ip=10.0.3.199
VBoxManage natnetwork modify --netname pve-net --port-forward-4 "pve-web:tcp:[127.0.0.1]:8006:[10.0.3.10]:8006"
VBoxManage natnetwork modify --netname pve-net --port-forward-4 "pve-ssh:tcp:[127.0.0.1]:2240:[10.0.3.10]:22"
VBoxManage natnetwork list
```

- DHCP hands out `.100–.199` to nested VMs and containers; Proxmox itself gets the static `.10`.
- The gateway and DNS proxy of a NAT Network is `10.0.3.1`.
- The port forwards make Proxmox's web interface available at `https://localhost:8006` and its SSH at `localhost:2240`, **only** on your host (`127.0.0.1`), not on your home network.

In the GUI: **File → Tools → Network Manager → NAT Networks**.

### Step 3: Create the Proxmox VM

| Setting | Value | Why |
|---|---|---|
| Name | `pve-lab-01` | |
| Type / Version | Linux / Debian (64-bit) | Proxmox is based on Debian |
| Memory | 6144 MB (4096 is the minimum that's still usable) | Proxmox plus its guests |
| CPUs | 2–4 (not more than half your physical cores) | Nested guests share these |
| Disk | 64 GB VDI, dynamically allocated | Room for ISOs, templates and guests |
| Network | Adapter 1: NAT Network `pve-net`, Promiscuous Mode **Allow All** | See *How it works* |
| ISO | The Proxmox ISO | |
| Unattended install | **Off** | VirtualBox doesn't know the Proxmox installer |

Then enable nested virtualization. With the VM powered off:

```bash
VBoxManage modifyvm pve-lab-01 --nested-hw-virt on
VBoxManage modifyvm pve-lab-01 --nic1 natnetwork --nat-network1 pve-net --nic-promisc1 allow-all
VBoxManage showvminfo pve-lab-01 | grep -iE 'nested|NIC 1'
```

In the GUI: **Settings → System → Processor → Enable Nested VT-x/AMD-V**. If it's greyed out, VirtualBox can't use the CPU directly: go to [EL1](EL1%20When%20VirtualBox%20Fails.md).

### Step 4: Install Proxmox VE

Start the VM, choose **Install Proxmox VE (Graphical)** and follow the installer:

| Screen | Choose |
|---|---|
| Target disk | The 64 GB disk, **Options → Filesystem: ext4** (ZFS needs much more memory) |
| Location and time zone | Yours |
| Password and email | A strong root password (store it in your password manager, 0S1). An email address is required: use a placeholder in your lab domain, like `admin@lab.home.arpa` |
| Management network | Interface: the only one. **Hostname (FQDN)**: `pve-lab-01.lab.home.arpa` · **IP (CIDR)**: `10.0.3.10/24` · **Gateway**: `10.0.3.1` · **DNS**: `10.0.3.1` |

Install, let it reboot, and remove the ISO when asked (**Devices → Optical Drives → Remove disk**). The console shows the address of the web interface: `https://10.0.3.10:8006`. From your host, use the port forward instead:

**`https://localhost:8006`**

Your browser warns about the certificate: Proxmox uses a self-signed one. For your own lab that's expected; accept it for this site. Log in as `root`, realm **Linux PAM**. A message about **No valid subscription** appears: it's normal for the free version, click **OK**.

Take a snapshot now: `VBoxManage snapshot pve-lab-01 take pve-installed` (with the VM powered off, or live, which takes longer).

### Step 5: Updates without a subscription

Proxmox is free, but its default **enterprise** package repository needs a paid subscription. For a lab, switch to the free **no-subscription** repository:

**Datacenter → pve-lab-01 → Updates → Repositories**: select each **enterprise** repository → **Disable**. Then **Add → No-Subscription → Add**.

Then **Updates → Refresh**, and **Upgrade**. Or in the shell (**pve-lab-01 → Shell**): `apt update && apt full-upgrade -y`.

### Step 6: Check nested virtualization

In the Proxmox shell:

```bash
grep -cE 'vmx|svm' /proc/cpuinfo        # more than 0
ls -l /dev/kvm                          # exists: KVM can be used
```

If both fail, nested virtualization isn't working. Containers will still work; for VMs, see *Troubleshooting*.

### Step 7: A container

1. **pve-lab-01 → local → CT Templates → Templates** → choose a **Debian** or **Ubuntu** standard template → **Download**.
2. **Create CT** (top right): CT ID `100`, hostname `ct-web-01`, a password; the template; disk 4 GB; 1 core; 512 MB memory; network **vmbr0**, IPv4 **DHCP**; DNS: use host settings.
3. Start it, open its **Console**, log in as `root`: `ip -br a` (an address from `10.0.3.100–199`), `ping -c 3 ubuntu.com`.

That address came from VirtualBox's NAT Network DHCP server, **through** two layers of virtualization.

### Step 8: A small VM

1. Upload a small ISO: **local → ISO Images → Upload** (the Ubuntu Server ISO you already have works, but is large; any small Linux ISO is fine).
2. **Create VM**: ID `101`, name `vm-test-01`; the ISO; disk 10 GB; 1 core; 1024 MB memory; network **vmbr0**.
3. Start it and watch the console. If it boots and the installer runs at normal speed, nested virtualization works. You don't need to finish the installation: you can delete the VM afterwards.

### Step 9: Shut down properly

Always shut down the **guests first**, then Proxmox (**pve-lab-01 → Shutdown**, which also stops guests), then VirtualBox sees it power off. Don't save the state of a VirtualBox VM that runs its own VMs: restore from saved state with nested guests is fragile.

---

## Check that it works

- [ ] The web interface opens at `https://localhost:8006` from your host.
- [ ] Proxmox updates from the no-subscription repository without errors.
- [ ] `/dev/kvm` exists in Proxmox.
- [ ] Container `100` has an IP from `10.0.3.100–199` and reaches the internet.
- [ ] VM `101` boots its ISO.
- [ ] Your lab README has `pve-lab-01` in the IP table and a note on how to reach it.

## Break it on purpose

1. **Nested off.** Shut down Proxmox, run `VBoxManage modifyvm pve-lab-01 --nested-hw-virt off`, start it. Does the container still start? Does VM 101? Read the error in the Proxmox task log. Turn it on again.
2. **Promiscuous off.** Set `--nic-promisc1 deny` (with Proxmox off), start it, and reboot the container so it asks for a new address. Does Proxmox itself still have network? Does the container? Explain the difference. Set it back to `allow-all`.
3. **Wrong gateway.** In Proxmox, **System → Network → vmbr0 → Edit**, set the gateway to `10.0.3.2`, **Apply Configuration**. What still works (the web interface over the port forward?) and what doesn't (`apt update`)? Fix it.

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| `ssh -p 2240 root@localhost` | SSH into Proxmox from your host through the port forward |
| **Datacenter → Options → Console Viewer: xterm.js** | A copy-paste friendly text console for containers and Linux VMs |
| `pct list`, `qm list` | Containers and VMs from the Proxmox shell |
| `pct enter 100` | A root shell in container 100 without a password |
| Container **Options → Start at boot** | Your services come back after a Proxmox restart |
| Proxmox VM **Options → KVM hardware virtualization: No** | Runs a VM without KVM (very slow emulation). Only as a last resort when nesting fails |
| Templates in Proxmox | **Right-click a VM → Convert to template**, then **Clone**: the same idea as EL4, built in |

### Fun facts

- **Proxmox VE is open source and from Austria.** It was first released in 2008 by Proxmox Server Solutions in Vienna, and combines two Linux technologies: **KVM** for VMs and **LXC** for containers.
- **Clouds run nested too.** Many cloud providers let you turn on nested virtualization in their VMs, so people can run Hyper-V, KVM or emulators inside cloud machines for testing.
- **"Inception" levels.** You could, in theory, run VirtualBox inside Proxmox inside VirtualBox. Each level costs speed, and after two levels it's mostly a party trick.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "Have you worked with a Type 1 hypervisor?" | "Yes, with Proxmox VE. I didn't have spare hardware, so I ran it nested in VirtualBox: Proxmox with a container and a VM inside, web interface through a port forward, updates from the no-subscription repository. I learned the networking side the hard way: the nested guests need promiscuous mode on the outer adapter because they have their own MAC addresses behind the bridge." |
| "What's the difference between a VM and a container?" | "A VM has its own kernel on virtual hardware; a container shares the host's kernel and is isolated by it. In my Proxmox lab the container started without nested virtualization, and the VM didn't. That's the difference, shown." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| **Enable Nested VT-x/AMD-V** is greyed out | VirtualBox runs through Hyper-V (Windows) or can't use VT-x. See [EL1](EL1%20When%20VirtualBox%20Fails.md). The `VBoxManage` command may work even when the GUI box is grey |
| A Proxmox VM fails: *KVM virtualisation configured, but not available* | Nested virtualization isn't active: `/dev/kvm` missing. Check the setting, the host's hypervisor, and on AMD hosts that SVM is enabled in the firmware |
| `https://localhost:8006` doesn't open | Port forward missing or wrong (`VBoxManage natnetwork list`), Proxmox not at `10.0.3.10`, or you typed `http` instead of `https` |
| The container has no IP | Promiscuous mode isn't `allow-all`, the container isn't on `vmbr0`, or the NAT Network's DHCP is off |
| `apt update` in Proxmox: `401 Unauthorized` | The enterprise repository is still enabled. Disable it (Step 5) |
| `apt update`: can't resolve host names | DNS: **System → DNS** should be `10.0.3.1`. If that doesn't work, use your home router's address as DNS |
| Everything is very slow | Not enough memory: Proxmox plus guests swap inside a VM that the host may also swap. Close other VMs (EL2), give Proxmox more memory, or use containers instead of VMs |
| Proxmox doesn't boot after a VirtualBox upgrade | Check that nested virtualization is still on, and read the VM's `VBox.log` (EL1) |

## Official documentation

- Proxmox: [Proxmox VE Administration Guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html) · [System requirements](https://pve.proxmox.com/wiki/System_Requirements) · [Installation](https://pve.proxmox.com/wiki/Installation) · [Nested virtualization](https://pve.proxmox.com/wiki/Nested_Virtualization) · [Network configuration](https://pve.proxmox.com/wiki/Network_Configuration) · [Package repositories](https://pve.proxmox.com/wiki/Package_Repositories) · [Linux containers](https://pve.proxmox.com/wiki/Linux_Container) · [Downloads](https://www.proxmox.com/en/downloads)
- VirtualBox manual: [Nested virtualization](https://www.virtualbox.org/manual/topics/AdvancedTopics.html#nested-virt) · [NAT Network](https://www.virtualbox.org/manual/topics/networkingdetails.html#network_nat_service) · [`VBoxManage natnetwork`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-natnetwork) · [`VBoxManage dhcpserver`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-dhcpserver) · [`VBoxManage modifyvm`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-modifyvm)
