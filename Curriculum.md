# Curriculum: lessons by level

Every lesson of the course, level by level: what it covers, which tracks of the [skills matrix](README.md#the-skills-matrix) it teaches, and what you have built when you finish it. At the end there is a lessons × tracks matrix to check that every cell of the skills matrix is covered.

### How lessons are numbered

Every lesson ID has three parts: **level**, **track letter**, **number of the lesson in that track at that level**.

> **1W2** = Level **1** (Junior) · **W**indows & AD · the **2**nd Windows lesson of the Junior level

| Letter | Track | | Letter | Track |
|---|---|---|---|---|
| **L** | Linux | | **A** | Automation |
| **W** | Windows & Active Directory | | **M** | Monitoring & Backup |
| **N** | Networking | | **S** | Security |
| **I** | Identity & Access | | **O** | Operations & Leadership |
| **C** | Cloud & Virtualization | | **X** | Capstone project of the level |

- A lesson often touches several tracks, but its ID uses its **main** track (● in the matrices below).
- To follow **one topic from the beginning**, take every lesson with its letter in order: `0L1 → 0L2 → 1L1 → 1L2 → 2L1 …`. See [Lessons by track](#lessons-by-track).
- To follow **one level**, use the tables below: they list the lessons in the recommended order, which matters because lessons build on each other (for example, 1W1 needs the Proxmox server from 1C1).
- Lesson files are named after their ID: `0C1 Virtualize Everything.md`. New lessons get the next free number in their track, so existing IDs never change.

**Track columns** in the tables: LIN Linux · WIN Windows & AD · NET Networking · IAM Identity & Access · CLD Cloud & Virtualization · AUT Automation · MON Monitoring & Backup · SEC Security · OPS Operations & Leadership

**Status:** ✅ Ready · 🚧 In progress · 📋 Planned

---

## Level 0 · Trainee

From "never created a VM" to a documented home lab with Linux and Windows machines you manage remotely.

| ID | Lesson | Tracks | Topics | You build | Status |
|---|---|---|---|---|---|
| 0C1 | [Virtualize Everything](0%20-%20Trainee/0C1%20Virtualize%20Everything.md) | **CLD** · NET · IAM · OPS | What virtualization is · hypervisor types · VirtualBox · installing Ubuntu Server and Windows 11 in VMs · VM network modes · snapshots and clones · lab naming scheme · password manager for the lab | Ubuntu and Windows VMs with SSH and RDP access, `clean-install` snapshots, lab document | ✅ |
| 0L1 | [Linux Basics: SSH, Packages, Network, Editors](0%20-%20Trainee/0L1%20Linux%20Basics.md) | **LIN** · AUT · SEC | How SSH works · password and key login · turning off password logins · `apt` install/update/remove · `ip a`, static IP with netplan · `nano` and `vim` · connecting from Windows | Key-only SSH, static IP on the Host-only network, an Ubuntu Desktop VM | ✅ |
| 0L2 | [The Linux Command Line: Files, Pipes, Processes](0%20-%20Trainee/0L2%20The%20Linux%20Command%20Line.md) | **LIN** · MON | Filesystem tree (`/etc`, `/home`, `/var`) · absolute and relative paths · `ls`, `cd`, `cp`, `mv`, `rm`, `mkdir` · viewing files (`cat`, `less`, `head`, `tail`) · `find` · `man` and `--help` · users, `root` and `sudo` · pipes and redirection · `top` and `htop` | Cheat sheet of your own, a folder structure built from the command line, aliases, one-line pipelines for logs and disk space | 🚧 |
| 0W1 | [Windows Basics: Accounts, Remote Desktop, Monitoring](0%20-%20Trainee/0W1%20Windows%20Basics.md) | **WIN** · MON · SEC | Windows editions · Settings vs Control Panel · local users and groups · administrator vs standard user · RDP settings and Network Level Authentication · Task Manager and Resource Monitor · where Windows keeps programs and user data | Static IP, standard user and separate admin account, RDP with NLA for a non-admin user, a performance baseline | 🚧 |
| 0N1 | [How Networks Work: IP, DNS, Gateway, and the Road to a Website](0%20-%20Trainee/0N1%20How%20Networks%20Work.md) | **NET** | IP address, subnet mask, gateway, DNS server · public vs private addresses · your home router and Wi-Fi · what happens when you open a website · `ipconfig`/`ip a`, `ping`, `traceroute`/`tracert`, `nslookup` | A diagram of your home network and lab, traced from your laptop to a website | 🚧 |
| 0A1 | [Your First Script and Your First Backup](0%20-%20Trainee/0A1%20Your%20First%20Script%20and%20Your%20First%20Backup.md) | **AUT** · MON | What a script is · shebang and `chmod +x` · variables and arguments · `tar` and `rsync` · why backups matter · the 3-2-1 rule · checking a backup | A Bash script that backs up a folder from one VM to another | 🚧 |
| 0S1 | [Staying Safe: Passwords, 2FA, Updates, Phishing, Malware](0%20-%20Trainee/0S1%20Staying%20Safe.md) | **SEC** · IAM | Strong passwords and passphrases · password managers · 2FA and authenticator apps · OS and app updates · phishing: how to spot it · antivirus and Windows Defender basics | 2FA on your own accounts, updates on all VMs, a phishing checklist | 🚧 |
| 0O1 | [How IT Support Works: Tickets, Users, Documentation](0%20-%20Trainee/0O1%20How%20IT%20Support%20Works.md) | **OPS** | Helpdesk, Tier 1–3 and escalation · what a ticket is · writing a good ticket · documenting your work · asking for help well | Three well-written tickets for problems you met in your lab, a lab README | 🚧 |
| **0X** | **[Capstone: your documented home lab](0%20-%20Trainee/0X%20Capstone%20-%20Your%20Documented%20Home%20Lab.md)** | All | Linux and Windows VMs reachable over SSH (keys only) and RDP · static IP · backup script · lab README with naming scheme, network diagram and password database | The lab you use for the rest of the course | 🚧 |

---

## Level 1 · Junior

From one lab VM to a small office: router, domain, file server, backups and monitoring, supported like a real helpdesk.

### Module A · Lab server and network

| ID | Lesson | Tracks | Topics | You build | Status |
|---|---|---|---|---|---|
| 1C1 | Proxmox: Your Lab Server | **CLD** · LIN | Type 1 hypervisor · installing Proxmox (spare PC or nested in VirtualBox) · storage and bridges · VMs vs LXC containers · VM templates · cloud-init | Proxmox host with an Ubuntu template you clone in seconds | 📋 |
| 1N1 | IP Addressing and Subnets | **NET** | Binary and CIDR · subnet masks · private ranges · splitting a network into subnets · gateway and broadcast · IPv6 basics | Address plan for the office lab | 📋 |
| 1N2 | Your Own Router with OpenWRT | **NET** · SEC | WAN and LAN · DHCP server and reservations · NAT and double NAT · port forwarding · firewall zones | OpenWRT VM routing the office network | 📋 |
| 1N3 | DNS in Practice | **NET** | How resolution works · record types (A, AAAA, CNAME, MX, TXT, PTR, SRV) · local DNS on the router · TTL and caching · `dig` and `nslookup` troubleshooting | Local names for every lab machine | 📋 |

### Module B · Linux administration

| ID | Lesson | Tracks | Topics | You build | Status |
|---|---|---|---|---|---|
| 1L1 | Users, Groups and Permissions | **LIN** · SEC | Users and groups · `/etc/passwd`, `/etc/shadow` · `chmod`, `chown`, `umask` · special bits · `sudo` rules · least privilege | Shared team folders with correct permissions | 📋 |
| 1L2 | Services, Logs and Scheduled Tasks | **LIN** · AUT | Package repositories · systemd services · `journalctl` and `/var/log` · processes and signals · disk space · `cron` | A file server (Samba) running as a service, a nightly cron job | 📋 |

### Module C · Windows and Active Directory

| ID | Lesson | Tracks | Topics | You build | Status |
|---|---|---|---|---|---|
| 1W1 | Build an Active Directory Domain | **WIN** · NET · IAM | Domain controller · AD DNS · joining computers · users, groups and OUs · naming conventions | Domain with a DC, joined Windows client, OU structure | 📋 |
| 1W2 | Group Policy and File Shares | **WIN** · SEC | GPO basics and processing order · mapped drives and printers · password policy · share vs NTFS permissions | Department shares with drive mappings via GPO | 📋 |

### Module D · Automation

| ID | Lesson | Tracks | Topics | You build | Status |
|---|---|---|---|---|---|
| 1A1 | Bash Scripting | **AUT** · LIN | Variables, conditions, loops, functions · exit codes · arguments · logging · safe scripts (`set -euo pipefail`) | Improved backup script with logging and error handling | 📋 |
| 1A2 | PowerShell Basics | **AUT** · WIN | Cmdlets and the pipeline · objects · help and discovery · CSV import · AD module | Script that creates AD users from a CSV | 📋 |
| 1A3 | Git Basics | **AUT** · OPS | Repositories, commits, branches · `.gitignore` · GitHub/GitLab · keeping scripts and configs in Git | Git repository with all your lab scripts | 📋 |

### Module E · Users, backups and protection

| ID | Lesson | Tracks | Topics | You build | Status |
|---|---|---|---|---|---|
| 1I1 | Cloud Identity: Microsoft 365 and Google Workspace | **IAM** · OPS | Admin consoles · creating and licensing users · onboarding and offboarding · MFA enforcement and resets · shared mailboxes | Onboarding and offboarding checklist | 📋 |
| 1M1 | Backups That Work | **MON** | Backup jobs and schedules · Proxmox Backup / restic / Windows Server Backup · retention · **test restores** | Scheduled backups of the office VMs and one tested restore | 📋 |
| 1M2 | Monitoring with Zabbix | **MON** | Zabbix server and agents · templates · basic checks (CPU, disk, ping, services) · triggers and notifications | Zabbix watching every office machine, alerts to email or Telegram | 📋 |
| 1S1 | Securing Endpoints | **SEC** · WIN · LIN | Patching (unattended-upgrades, Windows Update policy) · host firewalls (`ufw`, Windows Firewall) · Microsoft Defender · removing local admin rights | Patched, firewalled endpoints without daily admin rights | 📋 |
| 1C2 | First Steps in Azure and AWS | **CLD** · SEC | Accounts and free tiers · regions · creating a VM · security groups / NSGs · budgets and cost alerts · deleting what you don't use | One VM in each cloud, budget alerts | 📋 |

### Module F · Support

| ID | Lesson | Tracks | Topics | You build | Status |
|---|---|---|---|---|---|
| 1O1 | Helpdesk Like a Pro | **OPS** | Ticketing systems (GLPI, osTicket) · Tier 1–2 workflow · priorities and SLAs · runbooks · talking to users · escalation with details | Ticketing system with runbooks for the top 5 requests | 📋 |
| **1X** | **Capstone: office in a box** | All | OpenWRT router · AD domain · Linux file server · backups with a tested restore · Zabbix monitoring · onboarding runbook | A small office running in VMs | 📋 |

---

## Level 2 · Middle

From a working office to an automated, observable and secure one that you own end to end.

### Module A · Networks

| ID | Lesson | Tracks | Topics | You build | Status |
|---|---|---|---|---|---|
| 2N1 | VLANs and Trunks | **NET** | 802.1Q · access and trunk ports · VLAN-aware bridges in Proxmox · VLANs on OpenWRT/OPNsense | Office split into user, server, guest and management VLANs | 📋 |
| 2N2 | Routing and Firewall Rules | **NET** · SEC | Static routes · inter-VLAN routing · stateful firewall rules · default deny · OPNsense/pfSense | Firewall policy between VLANs | 📋 |
| 2N3 | VPNs | **NET** · CLD | WireGuard and IPsec · remote-access VPN · site-to-site VPN to the cloud | Remote access for staff, tunnel to a cloud network | 📋 |
| 2N4 | Enterprise Wi-Fi with 802.1X | **NET** · IAM | WPA2/WPA3-Enterprise · RADIUS · authentication against AD · guest Wi-Fi | Wi-Fi login with domain accounts | 📋 |

### Module B · Linux services

| ID | Lesson | Tracks | Topics | You build | Status |
|---|---|---|---|---|---|
| 2L1 | Storage: LVM and NFS | **LIN** | Disks and partitions · LVM volumes and resizing · ext4 vs XFS · NFS exports and mounts | Resizable storage and a shared NFS volume | 📋 |
| 2L2 | Web Services with nginx | **LIN** · SEC | Virtual hosts · reverse proxy · TLS with Let's Encrypt · logs | Internal sites behind one reverse proxy with HTTPS | 📋 |
| 2L3 | Containers: Docker and Compose | **LIN** · CLD | Images, containers, volumes, networks · Docker Compose · updates and data persistence · containers vs VMs | Self-hosted apps (wiki, password manager) in Compose | 📋 |
| 2L4 | Linux Performance Troubleshooting | **LIN** · MON | Load average · CPU, memory, disk I/O, network · `top`, `vmstat`, `iostat`, `ss`, `strace`, `lsof` · OOM killer | Troubleshooting runbook tested on a broken server | 📋 |

### Module C · Windows and identity

| ID | Lesson | Tracks | Topics | You build | Status |
|---|---|---|---|---|---|
| 2W1 | Active Directory at Scale | **WIN** · NET | Sites and replication · second DC · DNS integration · FSMO roles · GPO troubleshooting (`gpresult`, RSoP) | Two-site domain with healthy replication | 📋 |
| 2W2 | Hybrid Identity with Entra ID | **WIN** · IAM · CLD | Entra ID basics · Entra Connect sync · hybrid join · licensing overview | On-prem AD synced to Entra ID | 📋 |
| 2I1 | Single Sign-On | **IAM** | SAML and OIDC · Keycloak · AD/LDAP federation · access reviews | SSO for your self-hosted apps through Keycloak | 📋 |

### Module D · Automation

| ID | Lesson | Tracks | Topics | You build | Status |
|---|---|---|---|---|---|
| 2A1 | Configuration Management with Ansible | **AUT** · LIN · WIN | Inventory · playbooks and roles · idempotency · templates · `--check --diff` | Ansible rebuilding your Linux servers from scratch | 📋 |
| 2A2 | Infrastructure as Code with Terraform | **AUT** · CLD | Providers and resources · state and remote backends · variables and modules · Proxmox and cloud providers | Lab and cloud VMs created by Terraform | 📋 |
| 2A3 | Python for Sysadmins | **AUT** | Scripts vs Bash · files, CSV and JSON · `requests` and APIs · virtual environments | Script that reports users and machines from an API | 📋 |
| 2A4 | CI/CD for Infrastructure | **AUT** · OPS | GitLab CI pipelines · linting and validation · running Ansible and Terraform from CI · merge requests | Pipeline that applies changes after review | 📋 |
| 2C1 | Cloud Infrastructure | **CLD** · IAM · NET | Cloud VMs and storage · IAM roles and least privilege · VPC/VNet design · cost basics | Small cloud network built the right way | 📋 |

### Module E · Observability and recovery

| ID | Lesson | Tracks | Topics | You build | Status |
|---|---|---|---|---|---|
| 2M1 | Prometheus, Grafana and Alerting | **MON** | Exporters and metrics · PromQL basics · Grafana dashboards · alerting design (what deserves a page) | Dashboards and useful alerts for the office | 📋 |
| 2M2 | Central Logging | **MON** · SEC | Why central logs · Loki or Graylog · shipping Linux and Windows logs · searching and retention | All logs in one place | 📋 |
| 2M3 | Disaster Recovery | **MON** · OPS | RPO and RTO · DR plan · offsite backups · restore drills | Written DR plan and a full restore drill | 📋 |

### Module F · Security

| ID | Lesson | Tracks | Topics | You build | Status |
|---|---|---|---|---|---|
| 2S1 | Hardening and Vulnerability Scanning | **SEC** · LIN · WIN | CIS Benchmarks · Lynis/OpenSCAP · OpenVAS/Greenbone · fixing findings | Hardened servers and a scan report | 📋 |
| 2S2 | Endpoint Management: MDM and EDR | **SEC** · WIN | Intune basics · compliance policies · disk encryption · EDR (Defender for Endpoint, Wazuh) | Managed, encrypted endpoints reporting to an EDR | 📋 |
| 2S3 | Secrets Management | **SEC** · AUT | Why secrets don't belong in Git · Ansible Vault, sops · HashiCorp Vault / Bitwarden | Secrets removed from scripts and repositories | 📋 |

### Module G · Operations

| ID | Lesson | Tracks | Topics | You build | Status |
|---|---|---|---|---|---|
| 2O1 | Incidents, Changes and Mentoring | **OPS** | Incident management · root cause analysis and blameless post-mortems · change management · mentoring juniors | Post-mortem of a simulated outage, change request template | 📋 |
| **2X** | **Capstone: automate the office** | All | Rebuild the office with Ansible and Terraform · VLANs · VPN to the cloud · SSO with Keycloak · Grafana dashboards · tested DR plan | An office you can rebuild from Git | 📋 |

---

## Toolkit · The Tools You Use Every Day

Short setup guides for tools used throughout the course. Do T1, T2, T3 and T5 before or together with 0C1, the others when needed. Overview: [Toolkit](Toolkit/README.md).

| ID | Guide | What you get | When | Status |
|---|---|---|---|---|
| T1 | [KeePassXC: Your Password Database](Toolkit/T1%20KeePassXC%20-%20Your%20Password%20Database.md) | A lab password database: groups, generated passwords, auto-lock, Auto-Type and browser add-on, tested backup | Before 0C1 | 🚧 |
| T2 | [Obsidian: Your Lab Notebook](Toolkit/T2%20Obsidian%20-%20Your%20Lab%20Notebook.md) | A Markdown notes vault: lab docs, lesson notes, runbooks, daily log, templates, GitHub-friendly links | Before 0C1 | 🚧 |
| T3 | [Your Terminal and Remote Access](Toolkit/T3%20Terminal%20and%20Remote%20Access.md) | Windows Terminal and PowerShell 7, SSH config file, RDP clients, `scp` and WinSCP, checksums | With 0C1 and 0L1 | 🚧 |
| T4 | [VS Code: Your Editor for Scripts and Configs](Toolkit/T4%20VS%20Code%20-%20Your%20Editor%20for%20Scripts%20and%20Configs.md) | Extensions for Bash, ShellCheck, PowerShell and YAML, Linux line endings, Remote - SSH | Before 0A1 | 🚧 |
| T5 | [draw.io: Network Diagrams](Toolkit/T5%20draw.io%20-%20Network%20Diagrams.md) | Network diagram conventions, editable SVG for GitHub and notes | With 0C1 and 0N1 | 🚧 |
| T6 | [Wireshark: Seeing Network Traffic](Toolkit/T6%20Wireshark%20-%20Seeing%20Network%20Traffic.md) | Capturing, display and capture filters, ARP, DNS, TCP handshake, HTTP vs HTTPS, VM traffic behind NAT | After 0N1 | 🚧 |
| T7 | [Sysinternals: The Windows Admin Toolbox](Toolkit/T7%20Sysinternals%20-%20The%20Windows%20Admin%20Toolbox.md) | Process Explorer, Autoruns with a baseline, TCPView, Process Monitor, PsExec, BgInfo | After 0W1 | 🚧 |
| T8 | [Bootable USB Drives](Toolkit/T8%20Bootable%20USB%20Drives.md) | Verified ISOs, Rufus and `dd`, boot menu, UEFI and Secure Boot, live rescue system | Before 1C1 | 🚧 |
| T9 | [nmap: What's Listening on Your Network](Toolkit/T9%20nmap%20-%20What%20Is%20Listening%20on%20Your%20Network.md) | Host discovery, port states (open, closed, filtered), service versions, `ss` vs nmap, firewall checks, saved scans and `ndiff` | After 0S1 | 🚧 |
| T10 | GNS3: Network Labs | Optional: emulated networks of several routers and switches, VLANs, trunks and routing between sites. For learners heading towards network engineering | With 2N1 | 📋 |
| T11 | [VeraCrypt: Encrypted Containers and Drives](Toolkit/T11%20VeraCrypt%20-%20Encrypted%20Containers%20and%20Drives.md) | Verified install, encrypted container with the password in KeePassXC, mounting from GUI and command line, encrypted off-site backup, whole-USB encryption, header backups, which encryption tool for which job | After 0S1 | ✅ |
| T12 | [Ventoy: Many ISOs on One USB Stick](Toolkit/T12%20Ventoy%20-%20Many%20ISOs%20on%20One%20USB%20Stick.md) | Verified install, MBR or GPT, ISOs in folders, Secure Boot key enrolment, normal, GRUB2 and memdisk modes, `ventoy.json`, persistent live Ubuntu, update without losing ISOs | After T8 | ✅ |

---

## Extra Labs · VirtualBox Power Tools

Optional, problem-based labs for your home lab. No lesson depends on them. Each one solves a problem you're likely to meet, from start to finish, with checks, a break-fix exercise and links to the official VirtualBox documentation. Overview: [Extra Labs](Extra%20Labs/README.md).

| ID | Lab | Solves | Best time | Status |
|---|---|---|---|---|
| EL1 | [When VirtualBox Fails](Extra%20Labs/EL1%20When%20VirtualBox%20Fails.md) | VMs won't start or are very slow: firmware, Hyper-V and Memory integrity, Linux kernel modules, reading `VBox.log` | When something goes wrong, or after 0C1 | 🚧 |
| EL2 | [A Lab on 8 GB of RAM](Extra%20Labs/EL2%20A%20Lab%20on%208%20GB%20of%20RAM.md) | Too little memory: a resource budget, right-sized VMs, headless and saved state, which VMs each lesson needs | Before or during 0C1 | 🚧 |
| EL3 | [Lab Command Center](Extra%20Labs/EL3%20Lab%20Command%20Center.md) | Too much clicking: one script on the host to start, stop, snapshot and check the whole lab | After 0L2 or 0A1 | 🚧 |
| EL4 | [Templates and Linked Clones](Extra%20Labs/EL4%20Templates%20and%20Linked%20Clones.md) | Slow VM installs: a generalized Ubuntu template, linked clones in seconds, Sysprep for Windows | After 0L1 | 🚧 |
| EL5 | [Moving and Resizing VMs](Extra%20Labs/EL5%20Moving%20and%20Resizing%20VMs.md) | Full disks and new computers: growing disks and LVM, compacting, OVA export and import, moving VMs | When you need it | 🚧 |
| EL6 | [A Router VM and a Small Office Network](Extra%20Labs/EL6%20A%20Router%20VM%20and%20a%20Small%20Office%20Network.md) | A real office network: a Linux router with routing, NAT, firewall (nftables), DHCP and DNS (dnsmasq), jump host | After 0N1 | 🚧 |
| EL7 | [Proxmox Inside VirtualBox](Extra%20Labs/EL7%20Proxmox%20Inside%20VirtualBox.md) | No spare PC for Level 1: Proxmox VE nested in VirtualBox, with a container and a VM inside | Before 1C1 | 🚧 |

---

## Lessons by track

Every lesson of one track, from Trainee to Middle. Take them in this order to learn one topic from the beginning. Some lessons also build on lessons from other tracks (for example, 1W1 runs on the Proxmox server from 1C1): the level tables above show the full recommended order.

### L · Linux

- **0L1** [Linux Basics: SSH, Packages, Network, Editors](0%20-%20Trainee/0L1%20Linux%20Basics.md)
- **0L2** [The Linux Command Line: Files, Pipes, Processes](0%20-%20Trainee/0L2%20The%20Linux%20Command%20Line.md)
- **1L1** Users, Groups and Permissions
- **1L2** Services, Logs and Scheduled Tasks
- **2L1** Storage: LVM and NFS
- **2L2** Web Services with nginx
- **2L3** Containers: Docker and Compose
- **2L4** Linux Performance Troubleshooting

### W · Windows & Active Directory

- **0W1** [Windows Basics: Accounts, Remote Desktop, Monitoring](0%20-%20Trainee/0W1%20Windows%20Basics.md)
- **1W1** Build an Active Directory Domain
- **1W2** Group Policy and File Shares
- **2W1** Active Directory at Scale
- **2W2** Hybrid Identity with Entra ID

### N · Networking

- **0N1** [How Networks Work: IP, DNS, Gateway, and the Road to a Website](0%20-%20Trainee/0N1%20How%20Networks%20Work.md)
- **1N1** IP Addressing and Subnets
- **1N2** Your Own Router with OpenWRT
- **1N3** DNS in Practice
- **2N1** VLANs and Trunks
- **2N2** Routing and Firewall Rules
- **2N3** VPNs
- **2N4** Enterprise Wi-Fi with 802.1X

### I · Identity & Access

- **1I1** Cloud Identity: Microsoft 365 and Google Workspace
- **2I1** Single Sign-On

### C · Cloud & Virtualization

- **0C1** [Virtualize Everything](0%20-%20Trainee/0C1%20Virtualize%20Everything.md)
- **1C1** Proxmox: Your Lab Server
- **1C2** First Steps in Azure and AWS
- **2C1** Cloud Infrastructure

### A · Automation

- **0A1** [Your First Script and Your First Backup](0%20-%20Trainee/0A1%20Your%20First%20Script%20and%20Your%20First%20Backup.md)
- **1A1** Bash Scripting
- **1A2** PowerShell Basics
- **1A3** Git Basics
- **2A1** Configuration Management with Ansible
- **2A2** Infrastructure as Code with Terraform
- **2A3** Python for Sysadmins
- **2A4** CI/CD for Infrastructure

### M · Monitoring & Backup

- **1M1** Backups That Work
- **1M2** Monitoring with Zabbix
- **2M1** Prometheus, Grafana and Alerting
- **2M2** Central Logging
- **2M3** Disaster Recovery

### S · Security

- **0S1** [Staying Safe: Passwords, 2FA, Updates, Phishing, Malware](0%20-%20Trainee/0S1%20Staying%20Safe.md)
- **1S1** Securing Endpoints
- **2S1** Hardening and Vulnerability Scanning
- **2S2** Endpoint Management: MDM and EDR
- **2S3** Secrets Management

### O · Operations & Leadership

- **0O1** [How IT Support Works: Tickets, Users, Documentation](0%20-%20Trainee/0O1%20How%20IT%20Support%20Works.md)
- **1O1** Helpdesk Like a Pro
- **2O1** Incidents, Changes and Mentoring

---

## Lessons × tracks matrix

● main track of the lesson · ○ also covered

### Level 0 · Trainee

| Lesson | LIN | WIN | NET | IAM | CLD | AUT | MON | SEC | OPS |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0C1 Virtualize Everything | ○ | ○ | ○ | ○ | ● | | | | ○ |
| 0L1 Linux Basics | ● | | ○ | | | ○ | | ○ | |
| 0L2 The Linux Command Line | ● | | | | | | ○ | | |
| 0W1 Windows Basics | | ● | ○ | ○ | | | ○ | ○ | |
| 0N1 How Networks Work | | | ● | | | | | | |
| 0A1 First Script and Backup | | | | | | ● | ○ | | |
| 0S1 Staying Safe | | | | ○ | | | | ● | |
| 0O1 How IT Support Works | | | | | | | | | ● |

### Level 1 · Junior

| Lesson | LIN | WIN | NET | IAM | CLD | AUT | MON | SEC | OPS |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1C1 Proxmox | ○ | | | | ● | | | | |
| 1N1 IP Addressing and Subnets | | | ● | | | | | | |
| 1N2 OpenWRT Router | | | ● | | | | | ○ | |
| 1N3 DNS in Practice | | | ● | | | | | | |
| 1L1 Users, Groups, Permissions | ● | | | | | | | ○ | |
| 1L2 Services, Logs, Cron | ● | | | | | ○ | | | |
| 1W1 Active Directory Domain | | ● | ○ | ○ | | | | | |
| 1W2 Group Policy and Shares | | ● | | | | | | ○ | |
| 1A1 Bash Scripting | ○ | | | | | ● | | | |
| 1A2 PowerShell Basics | | ○ | | | | ● | | | |
| 1A3 Git Basics | | | | | | ● | | | ○ |
| 1I1 Microsoft 365 / Google Workspace | | | | ● | | | | | ○ |
| 1M1 Backups That Work | | | | | | | ● | | |
| 1M2 Monitoring with Zabbix | | | | | | | ● | | |
| 1S1 Securing Endpoints | ○ | ○ | | | | | | ● | |
| 1C2 First Steps in Azure and AWS | | | | | ● | | | ○ | |
| 1O1 Helpdesk Like a Pro | | | | | | | | | ● |

### Level 2 · Middle

| Lesson | LIN | WIN | NET | IAM | CLD | AUT | MON | SEC | OPS |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 2N1 VLANs and Trunks | | | ● | | | | | | |
| 2N2 Routing and Firewall Rules | | | ● | | | | | ○ | |
| 2N3 VPNs | | | ● | | ○ | | | | |
| 2N4 802.1X Wi-Fi | | | ● | ○ | | | | | |
| 2L1 LVM and NFS | ● | | | | | | | | |
| 2L2 nginx | ● | | | | | | | ○ | |
| 2L3 Docker and Compose | ● | | | | ○ | | | | |
| 2L4 Linux Performance | ● | | | | | | ○ | | |
| 2W1 AD at Scale | | ● | ○ | | | | | | |
| 2W2 Entra ID | | ● | | ○ | ○ | | | | |
| 2I1 Single Sign-On | | | | ● | | | | | |
| 2A1 Ansible | ○ | ○ | | | | ● | | | |
| 2A2 Terraform | | | | | ○ | ● | | | |
| 2A3 Python | | | | | | ● | | | |
| 2A4 CI/CD for Infrastructure | | | | | | ● | | | ○ |
| 2C1 Cloud Infrastructure | | | ○ | ○ | ● | | | | |
| 2M1 Prometheus and Grafana | | | | | | | ● | | |
| 2M2 Central Logging | | | | | | | ● | ○ | |
| 2M3 Disaster Recovery | | | | | | | ● | | ○ |
| 2S1 Hardening and Scanning | ○ | ○ | | | | | | ● | |
| 2S2 MDM and EDR | | ○ | | | | | | ● | |
| 2S3 Secrets Management | | | | | | ○ | | ● | |
| 2O1 Incidents and Changes | | | | | | | | | ● |
