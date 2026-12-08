# Zero to Hero: IT Infrastructure

**A free, hands-on path from complete beginner to middle-level system administrator, ready to build infrastructure as code.**

Every level matches a real job grade: **Trainee → Junior → Middle**. Every lesson ends with practice in your own lab. You don't need any extra hardware to start: a computer with a 64-bit CPU, 8 GB RAM (16 GB recommended) and 100 GB free disk space is enough for Level 0.

> 🚧 **Work in progress.** Lessons are published level by level. See the [Roadmap](#roadmap) for what's ready, and ⭐ star or 👁 watch the repository to follow new lessons.

---

## Who this is for

The course prepares **generalist system administrators**: the people who run a company's whole IT infrastructure (servers, network, users, backups and security), not just one part of it. At Middle level the work moves from administering systems to building them as code, which is what employers call an **Infrastructure Engineer**.

- **Complete beginners and career changers** who want a first job in IT and don't know where to start. Begin with Level 0.
- **Helpdesk and junior admins** who want a clear plan to reach the next grade.
- **Future DevOps, cloud, network or security engineers** who want the infrastructure foundation those roles build on.

**What this course is not:** it doesn't train you for a DevOps, Kubernetes, cloud architect, network engineer or security analyst job directly. It touches all these areas, and gives you the base to specialise in any of them later.

**What you need:**

- A computer that can run virtual machines (see above). Later levels run several VMs at once, so 16 GB RAM, or a spare PC for the Proxmox lab server (lesson 1C1), makes them much more comfortable.
- Some Junior and Middle lessons use cloud services (Azure, AWS, Microsoft 365, Google Workspace). They have free tiers or trials, but sign-up usually needs a bank card, and trials expire. Those lessons will explain what you need and how to avoid charges.
- Basic English: all lessons and official documentation are in English.

---

## How the course works

### Levels = job grades

| Level               | After this level you can…                                                                   | Typical role                                   |
| ------------------- | ------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| **0 · Trainee** | Build your own lab, work in Linux and Windows, explain how the internet reaches your laptop | Trainee · Intern                               |
| **1 · Junior**      | Support users, follow runbooks, fix common problems in accounts, networks and endpoints     | Helpdesk · Junior System Administrator         |
| **2 · Middle**      | Own services end to end, automate routine work, troubleshoot without a manual               | System Administrator · Infrastructure Engineer |

Already comfortable with VMs, SSH and IP addresses? Check yourself against the [skills matrix](#the-skills-matrix). If you can already do everything in the Trainee column, start at Junior, but build the [Level 0 capstone lab](#capstone-projects) quickly: Junior lessons build on it.

### What changes from grade to grade

Employers don't tell grades apart only by the tools someone knows. They look at **how independently** you work and **how much you are responsible for**. Knowing Ansible doesn't make you Middle if you still need someone to tell you what to automate.

|                        | 0 · Trainee                                         | 1 · Junior                                                        | 2 · Middle                                                                  |
| ---------------------- | --------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------- |
| **Independence**       | Learns with step-by-step instructions and a mentor  | Does well-defined tasks alone, follows runbooks, escalates the rest | Owns a service end to end and decides how to run it; asks for help on design, not on steps |
| **Scope**              | Own lab                                             | Tickets: single users, computers and accounts                     | A whole service or system (mail, network, backups, a cluster)               |
| **Typical problem**    | "How do I do this?"                                 | "This is broken, and the fix is in the runbook"                   | "This is broken and nobody knows why" / "This has to be automated"          |
| **Output**             | A working lab and notes                             | Closed tickets, updated runbooks                                  | Working services, automation, documentation others can use                  |
| **When stuck**         | Asks right away                                     | Searches, tries, then escalates with details                      | Finds the root cause; escalates decisions, not problems                     |
| **Typical experience** | 0                                                   | 0–2 years                                                         | 2–5 years                                                                   |


### Tracks

The course covers nine tracks, each one deeper at every level. At Level 0, Identity and Monitoring & Backup are taught inside lessons of other tracks (passwords and 2FA in 0C1 and 0S1, backups in 0A1):

**Linux** · **Windows & Active Directory** · **Networking** · **Identity & Access** · **Cloud & Virtualization** · **Automation** · **Monitoring & Backup** · **Security** · **Operations & Leadership**

### Every lesson has the same structure

1. **Theory:** written for this course, with links only to official vendor documentation (VirtualBox, Ubuntu, Microsoft…), never to blogs or videos that can disappear or change.
2. **Practice:** hands-on tasks in your lab.
3. **Q&A:** questions to check you really understood.
4. **Extra tasks:** optional, for those who want to go deeper.
5. **Tips and Tricks (TaT):** time-saving shortcuts, fun facts, a few things to try just for fun, and **how to talk about this lab in a job interview**, with example answers to typical questions.

### Every level ends with

- **A capstone project:** one bigger lab that combines all tracks of the level.
- **Interview questions:** typical questions asked in interviews for this grade (coming later).
- **A "ready for the job" checklist:** be honest with yourself before moving on.

---

## The skills matrix

What each grade means in each track. Use it as a study plan, or to find your current level.

| Track | 0 · Trainee | 1 · Junior | 2 · Middle |
|---|---|---|---|
| **Linux** | Install Ubuntu in a VM · shell basics · files & folders · SSH & SSH keys · installing software with apt · static IP with netplan | Package repositories · users, groups & permissions · systemd services · logs · cron | Web servers (nginx) · storage (LVM, NFS) · Docker & Compose · performance troubleshooting |
| **Windows & Active Directory** | Install Windows · local users · RDP | Join a domain · users, groups & OUs · basic GPO · file shares & NTFS permissions | AD sites & replication · DNS integration · GPO troubleshooting · Entra ID |
| **Networking** | IP address · router & Wi-Fi · how a website loads · ping & traceroute | Subnets & CIDR · DHCP · DNS · NAT & double NAT · your own router with OpenWRT | VLANs & trunks · routing · firewall rules · site-to-site & remote VPN · 802.1X Wi-Fi |
| **Identity & Access** | Strong passwords · password manager · 2FA | Onboarding & offboarding · Google Workspace / Microsoft 365 user admin · MFA enforcement & resets | SSO with SAML & OIDC · Keycloak · AD/LDAP federation · access reviews |
| **Cloud & Virtualization** | What virtualization is · VirtualBox · VM network modes · snapshots | Proxmox · VM templates · first steps in Azure & AWS | Cloud VMs & storage · IAM roles · cloud networking (VPC/VNet) · cost basics |
| **Automation** | What a script is · first Bash script · nano & vim | Bash scripting · PowerShell basics · Git basics | Ansible · Terraform · Python · GitLab CI for infrastructure |
| **Monitoring & Backup** | Why backups matter · the 3-2-1 rule · Task Manager & top | Zabbix agents & basic checks · backup jobs · test restores | Prometheus & Grafana · alerting design · central logging · DR plan |
| **Security** | Updates · phishing awareness · antivirus basics | Patching · host firewalls · endpoint protection · least privilege | Hardening (CIS) · MDM · EDR · vulnerability scanning · secrets management |
| **Operations & Leadership** | How IT support works · writing a good ticket · documenting your lab | Ticketing & Tier 1–2 support · runbooks · talking to users | Incident management · root cause analysis · change management · mentoring juniors |

---

## Capstone projects

| Level | Project |
|---|---|
| **0 · Trainee** | **Your documented home lab:** Linux and Windows VMs reachable over SSH (keys only) and RDP, a static IP on the Host-only network, a first Bash script that backs up a folder to another VM, and a lab README with a naming scheme, a network diagram and a password database. |
| **1 · Junior** | **Office in a box:** an OpenWRT router, an AD domain, a Linux file server, backups, monitoring, and an onboarding runbook, all in VMs. |
| **2 · Middle** | **Automate the office:** rebuild it with Ansible and Terraform, add VLANs, a VPN to the cloud, SSO with Keycloak, Grafana dashboards and a tested DR plan. |

---

## Roadmap

The full list of lessons, with topics and a lessons × tracks matrix, is in **[Curriculum.md](Curriculum.md)**.

| Level | Lessons | Status |
|---|---|---|
| 0 · Trainee | 8 lessons + capstone | ✅ 0C1, 0L1 ready · 🚧 0L2, 0W1, 0N1, 0A1, 0S1, 0O1 and the 0X capstone in review |
| 1 · Junior | 17 lessons in 6 modules + capstone | 📋 Planned |
| 2 · Middle | 23 lessons in 7 modules + capstone | 📋 Planned |
| Extra Labs · VirtualBox Power Tools | 7 optional labs | 🚧 In review |
| **Cybersecurity branch** (blue team & red team, starting from Middle) | To be designed | 📋 Planned for the future |

✅ Ready · 🚧 In progress · 📋 Planned

---

## Repository structure

```
zero-to-hero/
├── 0 - Trainee/
│   ├── 0C1 Virtualize Everything.md
│   ├── 0L1 Linux Basics.md
│   └── …
├── 1 - Junior/            ← coming
├── 2 - Middle/            ← coming
├── Extra Labs/            ← optional labs: troubleshooting, templates, router VM, Proxmox…
├── Curriculum.md          ← all lessons, by level and by track
└── LICENSE.md             ← what you may and may not do with the course
```

Lesson files are named by their ID: **level + track letter + number**. For example, **1W2** is the second Windows lesson of the Junior level. To study one topic from the beginning, take all lessons with the same letter in order, for example `0L1 → 0L2 → 1L1 → …` for Linux. See [Curriculum.md](Curriculum.md#lessons-by-track).

---

## About the author

I'm **beefeater**, an IT infrastructure and security lead with **over 15 years** in the field. I've walked the whole path this course describes:

- **System administrator:** built office infrastructure from scratch: network design, servers, Active Directory, firewalls, VPNs and VLANs, backups and disaster recovery, and an office move without downtime.
- **Service desk and IT operations lead:** ran day-to-day IT for an organisation of 2,000+ users: support processes, disk encryption on hundreds of laptops, antivirus and asset inventory.
- **Lead IT engineer and team lead:** built and led distributed teams of system administrators across several countries. Introduced SLAs and KPIs, asset management, onboarding and offboarding processes, and career paths, training and mentoring for my engineers.
- **Cloud, identity and security:** migrations between Google Workspace and Microsoft 365 and between MDM platforms, Intune and Entra ID, Zero Trust access, endpoint and network protection, and preparing for SOC 2 and ISO 27001 audits.

**Why this course?** As a team lead I build and train teams of system administrators, and I kept seeing the same gap: plenty of courses teach one tool, but few show the whole job and what separates a Junior from a Middle. This course is the plan I wish I'd had when I started.

## Contact

- **Questions, mistakes, ideas:** open an issue in this repository, so everyone can see the answer.
- **Permissions, cooperation and anything private:** [beefeaterlab@gmail.com](mailto:beefeaterlab@gmail.com)

## Contributing

Found a mistake or have an idea for a lesson? Open an issue or a pull request.

By contributing, you confirm the text or code is your own work, and you allow the author to use, change and publish it as part of the course. See [LICENSE.md](LICENSE.md#5-contributions).

## License

© 2026 beefeater. The course is **free to use, but it is not open source**.

| What | License | In short |
|---|---|---|
| **Lessons, text, diagrams, questions** | All rights reserved | Free to read and use for your own learning. Copying, republishing, translating, adapting, or using it in other courses or training (paid or free) needs written permission |
| **Commands, configs and scripts** in code blocks | MIT | Use them freely in your labs, at work and in your own projects |

Full terms: [LICENSE.md](LICENSE.md). To ask for permission, email **beefeaterlab@gmail.com**.
