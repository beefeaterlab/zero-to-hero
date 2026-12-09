# T9 · nmap: What's Listening on Your Network

> 🚧 **Work in progress.** This guide is a draft under review. Content and steps may still change.

| | |
|---|---|
| **Type** | Toolkit guide · [all Toolkit guides](README.md) |
| **When** | After [0S1](../0%20-%20Trainee/0S1%20Staying%20Safe.md) (your first firewall). Then every time you build or change a firewall: [EL6](../Extra%20Labs/EL6%20A%20Router%20VM%20and%20a%20Small%20Office%20Network.md), 1S1, 1N2, 2N2, 2S1 |
| **Time** | 1–1.5 hours |
| **You will need** | Your host, `lab-ubu-01` (with `ufw` from 0S1), `lab-win-01` (0W1) |

## Why this tool

You write a firewall rule and believe the port is closed. But is it? **nmap** ("Network Mapper") answers from the **outside**, the way any other computer on the network sees your machine: which hosts are up, which ports are open, and which programs answer on them. Admins use it to check firewalls, find forgotten services, take a quick inventory of a network, and troubleshoot "the service is running, but I can't connect".

> **Scan only your own lab, and networks you have written permission to scan.** Scanning other people's computers can be illegal, and it breaks the rules of most internet providers, cloud providers and employers. At work, even on your own company's network, ask first: a scan can trigger security alarms.

### What you will have at the end

- nmap installed on your host.
- A list of every machine on your Host-only network, found by nmap.
- Scans of `lab-ubu-01` **without** and **with** its firewall, and an understanding of *open*, *closed* and *filtered*.
- A comparison of what's listening **inside** a VM (`ss`) with what's reachable from **outside** (nmap).
- Saved scans you can compare later to see what changed.

---

## Step 1: Install

Download from the official site: [nmap.org/download.html](https://nmap.org/download.html).

| Host | How |
|---|---|
| **Windows** | The installer. It includes **Npcap** (as with Wireshark, T6), the **Zenmap** graphical interface and **Ndiff** |
| **macOS** | The `.dmg` from the download page, or `brew install nmap` |
| **Ubuntu / Debian** | `sudo apt install nmap ndiff` |

Check: `nmap --version`.

Some scans need administrator rights (`sudo` on Linux and macOS; an admin terminal on Windows). Without them, nmap still works but uses slower or simpler methods. The commands below show `sudo` where it matters.

## Step 2: Find the machines on your lab network

Start the VMs you have, then:

```bash
sudo nmap -sn 192.168.56.0/24
```

`-sn` means "find hosts, don't scan ports". On a local network nmap asks with ARP (as you saw in Wireshark, T6), so it finds machines even if they block ping. The output lists each address that answered, with its MAC address and the maker of its network card: **PCS Systemtechnik** (VirtualBox's virtual network cards).

Compare the list with the IP table in your lab README. Anything you don't recognise? In your lab: the host itself (`.1`) and VirtualBox's DHCP server (`.100` or similar). In a company, an unknown device is worth a ticket.

## Step 3: Scan a server, without and with its firewall

On `lab-ubu-01`, turn the firewall off **for a moment** (if anything goes wrong, log in through the VM's window in VirtualBox), and start a small web server in a second session:

```bash
sudo ufw disable
python3 -m http.server 8000          # leave it running
```

On the host:

```bash
sudo nmap lab-ubu-01                  # or 192.168.56.10
```

nmap checks the 1,000 most common ports and reports something like:

```
PORT     STATE SERVICE
22/tcp   open  ssh
8000/tcp open  http-alt
```

Ports not listed are **closed**: the server answered "nothing here". Now turn the firewall back on (it still allows only SSH, from 0S1):

```bash
sudo ufw enable
```

Scan again. Port 8000 is now **filtered**, and so is everything else except 22. Stop the web server afterwards (`Ctrl+C`).

### What the states mean

| State | What happened | What it tells you |
|---|---|---|
| **open** | A program accepted the connection | A service is reachable. Is that intended? |
| **closed** | The machine answered "no program here" (a TCP reset) | Reachable host, nothing listening, **no firewall** blocking this port |
| **filtered** | No answer at all, or an "administratively prohibited" message | A **firewall** drops the traffic. You can't tell whether anything is listening behind it |

`--reason` adds the evidence for each state: `nmap --reason lab-ubu-01`.

## Step 4: What's running: service and version detection

```bash
sudo nmap -sV -p 22 lab-ubu-01
```

`-sV` talks to each open port to identify the program and its version: `OpenSSH 9.6p1 Ubuntu …`. That's exactly what an attacker looks at first, and why updates (0S1) matter: an old version with a known vulnerability is visible from the network.

More useful options:

| Option | Does |
|---|---|
| `-p 22,80,443` | Only these ports |
| `-p-` | All 65,535 TCP ports (slower, but finds services on unusual ports) |
| `--top-ports 100` | The 100 most common ports (fast) |
| `-sU --top-ports 20` | The most common **UDP** ports, such as DNS and DHCP (slow, needs admin rights) |
| `-O` | Guess the operating system (needs admin rights) |
| `-Pn` | Skip host discovery: scan even if the host doesn't seem to be up (for hosts that block ping and ARP isn't possible, such as across a router) |

## Step 5: Inside versus outside

On `lab-ubu-01`, list what's **listening**:

```bash
sudo ss -tulpn
```

You'll see more than nmap found, for example `127.0.0.53:53` (Ubuntu's local DNS resolver). It listens on **127.0.0.1** addresses only: the machine itself can use it, the network can't. Listening on `0.0.0.0` or `*` means "on every network interface".

| Inside (`ss`) | Outside (nmap) | Meaning |
|---|---|---|
| Listening on `0.0.0.0:22` | open | Reachable, as intended |
| Listening on `127.0.0.53:53` | not visible | Local only: safe by design |
| Listening on `0.0.0.0:8000` | filtered | Listening, but the firewall protects it |
| Not listening | closed or filtered | Nothing to reach |

Admins check both sides: `ss` shows what runs; nmap shows what the network can actually reach.

## Step 6: The Windows VM

```bash
sudo nmap -Pn lab-win-01              # or 192.168.56.20
```

Compare the result with 0W1: RDP (3389) should be **open**, because you allowed it. What else is open? If you see ports such as 135, 139 or 445 (Windows networking and file sharing), check which firewall profile the network uses (**Private** in 0W1) and whether you meant to share anything.

## Step 7: Save scans and compare them later

```bash
mkdir -p scans
sudo nmap -sV -oA scans/lab-2026-12-09 192.168.56.0/24
```

`-oA` saves three files: `.nmap` (readable), `.xml` (for tools) and `.gnmap` (for `grep`). Save a scan like this after you finish a lesson. Later, scan again and compare:

```bash
ndiff scans/lab-2026-12-09.xml scans/lab-2027-01-15.xml
```

Lines starting with `+` are new hosts or ports, `-` are ones that disappeared. A new open port you didn't plan is exactly what this is meant to catch. Keep the scan files in your lab notes, not in a public repository: they're a map of your network.

---

## Check that it works

- [ ] `nmap -sn` found every VM in your IP table, and you can explain every other address it found.
- [ ] You saw port 8000 change from **open** (no firewall) to **filtered** (with `ufw`), and closed ports turn **filtered** too.
- [ ] You can explain the difference between *closed* and *filtered* in one sentence.
- [ ] You compared `ss -tulpn` inside `lab-ubu-01` with an nmap scan from the host, and found at least one service that is local only.
- [ ] You have a saved baseline scan (`-oA`), and `ndiff` works on two scans.

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| Press `Space` (or `Enter`) during a scan | Shows progress and an estimated time left |
| `-v` | Prints open ports as soon as they're found, instead of at the end |
| `nmap -sn 192.168.56.0/24 -oG - \| grep Up` | Just the list of live hosts, one per line |
| `--open` | Shows only open ports: a short result on busy networks |
| `-T4` | Faster timing for your own fast lab network. Don't use aggressive timing on networks you don't run |
| **Zenmap** (Windows installer, or the Zenmap page) | A graphical interface with saved profiles and a network map. Good for learning the options |
| `scanme.nmap.org` | A server the nmap project provides so people can test nmap legally. Scan it lightly, and only that host |
| `nc -zv 192.168.56.10 22` (Linux/macOS) or `Test-NetConnection 192.168.56.10 -Port 22` (Windows) | Checks one port without nmap: often enough for "can I reach it?" |

### Fun facts

- **nmap was first published in 1997** by Gordon Lyon, known as Fyodor, as source code in the hacker magazine *Phrack*. It has been developed in the open ever since.
- **nmap is a film star.** In *The Matrix Reloaded* (2003), Trinity uses a real nmap scan to find an open SSH port before breaking in: one of the few accurate hacking scenes in movies. It has appeared in many films and series since.
- **"Filtered" means silence, and silence takes time.** A closed port answers immediately. A filtered port never answers, so nmap has to wait and retry. That's why scans of firewalled hosts are slower.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "How do you check which ports are open on a server?" | "From inside with `ss -tulpn`, which shows what's listening and on which address, and from outside with nmap, which shows what's actually reachable through the firewall. In my lab I compare both after every firewall change, and keep a baseline scan to compare with `ndiff`." |
| "What's the difference between a closed and a filtered port?" | "Closed: the host answered that nothing listens there, so no firewall blocked it. Filtered: no answer, so a firewall is dropping the traffic. I saw ports turn from closed to filtered on my lab server when I enabled `ufw`." |
| "Would you scan a network you're new to at work?" | "Only with permission. A scan can trigger security alerts and it may be against policy. I'd ask the network or security team first, and scan only the agreed range." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| `Note: Host seems down` | The host doesn't answer discovery (firewall, or across a router where ARP doesn't work). Add `-Pn` |
| `You requested a scan type which requires root privileges` | Run with `sudo` (Linux, macOS) or in an admin terminal (Windows) |
| Every port is **filtered**, even SSH you know works | You're scanning the wrong address or interface, or a firewall between you and the host. Check the IP and try `nc -zv` / `Test-NetConnection` on one port |
| The scan takes very long | Many filtered ports, or `-p-` / `-sU`. Scan fewer ports, use `--top-ports`, or `-T4` in your own lab |
| Windows: no results on the Host-only network | Npcap isn't installed, or another VPN or security tool interferes. Reinstall nmap with Npcap |
| `ndiff: command not found` | On Ubuntu it's a separate package: `sudo apt install ndiff` |

## Official documentation

- [nmap download](https://nmap.org/download.html) · [Reference guide (man page)](https://nmap.org/book/man.html) · [Options summary](https://nmap.org/book/man-briefoptions.html)
- [Port scanning basics: the port states](https://nmap.org/book/man-port-scanning-basics.html) · [Host discovery](https://nmap.org/book/man-host-discovery.html) · [Target specification](https://nmap.org/book/man-target-specification.html) · [Port specification](https://nmap.org/book/man-port-specification.html) · [Service and version detection](https://nmap.org/book/man-version-detection.html) · [Output](https://nmap.org/book/man-output.html) · [Timing and performance](https://nmap.org/book/man-performance.html)
- [Ndiff](https://nmap.org/ndiff/) · [Zenmap](https://nmap.org/zenmap/) · [Legal issues](https://nmap.org/book/legal-issues.html)
- Ubuntu: [`ss(8)`](https://manpages.ubuntu.com/manpages/noble/en/man8/ss.8.html)
