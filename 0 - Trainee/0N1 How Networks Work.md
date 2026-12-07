# 0N1 · How Networks Work: IP, DNS, Gateway, and the Road to a Website

> 🚧 **Work in progress.** This lesson is a draft under review. Content, commands and tasks may still change.

| | |
|---|---|
| **Level** | 0 · Trainee |
| **Tracks** | Networking (main) |
| **Target audience** | Beginners who have a working lab and want to understand what happens between "Enter" and a web page |
| **Prerequisites** | [0C1](0C1%20Virtualize%20Everything.md) and [0L1](0L1%20Linux%20Basics.md): `lab-ubu-01` (`192.168.56.10`). [0W1](0W1%20Windows%20Basics.md): `lab-win-01` (`192.168.56.20`). Access to your home router's admin page helps but is optional |
| **Time** | 7–9 hours (theory 3 h, practice 4–6 h) |
| **You will need** | Nothing new. Your host, your lab VMs, a phone on your home Wi-Fi |

## Lesson objective

Understand how computers find each other and talk, from your laptop to a website and back, and learn the handful of commands that find almost any network problem.

By the end of this lesson you can:

- explain what an IP address, subnet mask, gateway and DNS server are, and where a computer gets them;
- tell private from public addresses, and explain what your home router's NAT does;
- tell from an address and mask whether two machines are on the same network;
- explain step by step what happens when you open a website;
- use `ping`, `traceroute`/`tracert`, `nslookup`/`dig` and `ip`/`ipconfig` on Linux and Windows;
- troubleshoot "the internet doesn't work" in a fixed order, layer by layer.

### What you will have at the end

| Result | Used in |
|---|---|
| A **network diagram** of your home network and your lab: router, Wi-Fi, host, VMs, every IP, mask, gateway and DNS server | Every lesson from now on, and the 0X capstone |
| A **network inventory** table for your host and all VMs | 0X capstone, 1N1 |
| A **traceroute** from your laptop to a website, explained hop by hop | 1N1 (routing), job interviews |
| A **troubleshooting checklist** for "no internet" you tested on a broken VM | Helpdesk work, 0O1 |
| A `0N1-done` snapshot of the VMs you changed | A safe point to return to |

## Before you start

### You should already be able to

- Open a terminal on Linux and PowerShell on Windows, and SSH to `lab-ubu-01`.
- Read the output of `ip a` (0L1) and `ipconfig` (0W1).
- Explain the VirtualBox **NAT** and **Host-only** modes from [0C1](0C1%20Virtualize%20Everything.md).

You **don't** need any maths beyond counting to 255. Binary is explained once, briefly, and you won't have to calculate with it in this lesson.

### Quick self-check

- [ ] `ping 192.168.56.10` from my host works, and so does `ping 192.168.56.20` (0W1, Task 2).
- [ ] All VMs have a recent snapshot.
- [ ] I know where my home router is, and ideally its admin password (often on a sticker underneath).

## Your lab for this lesson

```
   Internet
      │
 ┌────┴─────────────┐  public IP from your provider, e.g. 203.0.113.45
 │ Home router      │  NAT · DHCP · DNS forwarder · Wi-Fi
 └────┬─────────────┘  LAN IP, e.g. 192.168.1.1
      │ home network, e.g. 192.168.1.0/24
 ┌────┴────────┐  ┌──────────┐
 │ Host        │  │ Phone    │
 │ 192.168.1.x │  │ (Wi-Fi)  │
 └────┬────────┘  └──────────┘
      │ VirtualBox
      ├── NAT (each VM: 10.0.2.15, gateway 10.0.2.2) ──▶ through the host to the internet
      └── Host-only 192.168.56.0/24
            ├── host        192.168.56.1
            ├── lab-ubu-01  192.168.56.10
            ├── lab-ubd-01  192.168.56.11 or DHCP
            └── lab-win-01  192.168.56.20
```

Your home addresses will differ: many routers use `192.168.0.x`, `192.168.1.x` or `10.0.0.x`. You'll find yours in Task 1.

---

## Theory

Everything you need for this lesson is in this file. **Theory** explains the ideas: addresses, masks, gateways, DNS, NAT and ports. The **[Step-by-step guide](#step-by-step-guide)** gives the commands for Linux and Windows side by side, and a troubleshooting method. Official documentation is linked in every section.

### A network in one picture

A **network** is computers that can send each other data. Two kinds you'll talk about every day:

- **LAN** (local area network): your home, an office floor. Devices talk to each other directly through switches and Wi-Fi access points.
- **WAN** (wide area network): links between places. The **internet** is the biggest WAN: millions of networks connected by routers.

Three kinds of boxes move the data:

| Device | Job | In your home |
|---|---|---|
| **Switch** | Connects devices **inside** one network, using MAC addresses | The LAN ports on the back of the router |
| **Access point** | A switch without cables: connects Wi-Fi devices to the network | The Wi-Fi in the router |
| **Router** | Connects **different** networks, using IP addresses. Decides where each packet goes next | The router itself, between your home and your provider |

A home "router" is all three in one box, plus a DHCP server, a DNS forwarder and a firewall.

### Two kinds of address: MAC and IP

| | MAC address | IP address |
|---|---|---|
| Looks like | `08:00:27:3a:5b:7c` | `192.168.56.10` |
| Belongs to | A network card. Set by the manufacturer | A computer on a particular network. Set by DHCP or by hand |
| Used for | Delivery **inside** one local network | Delivery **between** networks, end to end |
| Changes when you move? | No | Yes: a laptop at home and at the office has different IPs |
| Like… | A person's name | A postal address |

**ARP** (Address Resolution Protocol) connects the two: "Who has `192.168.56.10`? Tell me your MAC." Each computer keeps an **ARP cache** of answers. You'll see it with `ip neigh` and `arp -a`.

### IP addresses and subnet masks

**Official documentation:** [`man ip`](https://manpages.ubuntu.com/manpages/noble/en/man8/ip.8.html) · [`ipconfig`](https://learn.microsoft.com/windows-server/administration/windows-commands/ipconfig)

An **IPv4 address** is 32 bits, written as four numbers from 0 to 255: `192.168.56.10`. Every address has two parts:

```
 192.168.56 . 10
 └── network ┘  └ host (this computer)
```

The **subnet mask** says where the network part ends. It's written two ways:

| Mask | Prefix | Network part | Addresses in the network | Typical use |
|---|---|---|---|---|
| `255.0.0.0` | `/8` | first number | 16.7 million | Large companies (`10.0.0.0/8`) |
| `255.255.0.0` | `/16` | first two numbers | 65,536 | Campuses, big sites |
| `255.255.255.0` | `/24` | first three numbers | 256 (254 usable) | **Homes, small offices, your lab** |
| `255.255.255.128` | `/25` | three numbers and one bit | 128 (126 usable) | Splitting a /24 in two |

The `/24` means "the first 24 bits are the network". You'll do other sizes in 1N1. For now, `/24` covers almost everything you meet.

In every network, two addresses are reserved: the **first** is the network itself (`192.168.56.0`), the **last** is the **broadcast** address, "everyone on this network" (`192.168.56.255`). So a `/24` has **254** usable addresses: `.1` to `.254`.

**Same network or not?** With a `/24`, compare the first three numbers:

- `192.168.56.10` and `192.168.56.20`: same network → they talk **directly**.
- `192.168.56.10` and `192.168.1.25`: different networks → they need a **router**.

### The gateway

A computer sends traffic for its **own** network straight to the destination. Everything else goes to the **default gateway**: the router that knows the way out.

```
"Where does this packet go?"
   ├── Destination in my network (192.168.1.0/24)? ──▶ send directly (find MAC with ARP)
   └── Anywhere else? ──────────────────────────────▶ send to the gateway 192.168.1.1
```

That's the **routing table**, and on most computers it has just these two lines. See it with `ip route` (Linux) or `route print` (Windows). The `default` line, or `0.0.0.0/0`, is the gateway.

> This is why 0L1 and 0W1 told you **not** to set a gateway on the Host-only adapter. A computer should have **one** default gateway. Two of them, and traffic for the internet may go to a network with no way out.

### DNS: names to addresses

**Official documentation:** [`nslookup`](https://learn.microsoft.com/windows-server/administration/windows-commands/nslookup) · [`Resolve-DnsName`](https://learn.microsoft.com/powershell/module/dnsclient/resolve-dnsname) · [`man dig`](https://manpages.ubuntu.com/manpages/noble/en/man1/dig.1.html) · [`man resolvectl`](https://manpages.ubuntu.com/manpages/noble/en/man1/resolvectl.1.html)

Computers use IP addresses; people use names. **DNS** (Domain Name System) translates `www.example.com` into `203.0.113.80` (addresses in this lesson are examples; look up the real one in Task 4). It's a worldwide, distributed phone book.

How a name gets resolved:

```
 Your computer ──1──▶ its DNS server (usually your router, or the company's)
                        │ already in cache? → answer straight away
                        ▼ if not, it asks around:
                 2 ─▶ a root server:     "Who handles .com?"
                 3 ─▶ the .com servers:  "Who handles example.com?"
                 4 ─▶ example.com's own servers: "What's www.example.com?" → 203.0.113.80
 Your computer ◀──5── the answer, which everyone along the way caches for a while (the TTL)
```

The record types you'll meet first:

| Record | Holds | Example |
|---|---|---|
| **A** | An IPv4 address | `www.example.com → 203.0.113.80` |
| **AAAA** | An IPv6 address | `www.example.com → 2001:db8::80` |
| **CNAME** | Another name (an alias) | `shop.example.com → stores.provider.net` |
| **MX** | The mail servers for a domain | `example.com → mail.example.com` |
| **NS** | The servers responsible for a domain | `example.com → ns1.example.net` |

**TTL** (time to live) says how many seconds an answer may be cached. It's why a changed DNS record can take minutes or hours to reach everyone.

> **"It's always DNS."** A common admin joke, because it's so often true. If a website "doesn't work" but `ping 1.1.1.1` does, check DNS next.

### DHCP: where your settings come from

When a device joins a network, it asks: "I'm new, who can give me settings?" A **DHCP server** (on your router at home) answers with a **lease**:

| What DHCP gives | Example |
|---|---|
| IP address | `192.168.1.37` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.1.1` |
| DNS servers | `192.168.1.1` |
| Lease time | 24 hours: then the device asks again |

If no DHCP server answers, Windows gives itself an address from **`169.254.x.x`** (APIPA) and Linux may have no IPv4 address at all. A `169.254` address almost always means "DHCP failed".

Servers and printers usually get **static** addresses (set by hand, as you did in 0L1 and 0W1) or a **DHCP reservation** (the router always gives the same IP to the same MAC address).

### Public and private addresses, and NAT

**Official documentation:** [RFC 1918: private address space](https://www.rfc-editor.org/rfc/rfc1918) · [IANA special-purpose addresses](https://www.iana.org/assignments/iana-ipv4-special-registry/iana-ipv4-special-registry.xhtml)

IPv4 has only about 4.3 billion addresses, far fewer than devices. The solution: **private** address ranges anyone may use inside their own network, and which never appear on the internet.

| Range | Prefix | Where you'll see it |
|---|---|---|
| `10.0.0.0 – 10.255.255.255` | `10.0.0.0/8` | Companies, VirtualBox NAT (`10.0.2.x`) |
| `172.16.0.0 – 172.31.255.255` | `172.16.0.0/12` | Companies, Docker (`172.17.x.x`) |
| `192.168.0.0 – 192.168.255.255` | `192.168.0.0/16` | Homes, small offices, your Host-only network |

Some other special addresses:

| Address | Meaning |
|---|---|
| `127.0.0.1` (all of `127.0.0.0/8`) | **Loopback**: "this computer itself". Never leaves the machine |
| `169.254.x.x` | Self-assigned when DHCP failed |
| `100.64.0.0/10` | Used by some internet providers between you and them (carrier-grade NAT) |
| `0.0.0.0` | "Any address" or "no address", depending on context |
| `8.8.8.8`, `1.1.1.1` | Not special, just easy to remember: public DNS servers run by Google and Cloudflare. Handy for testing |

Everything else is **public**: unique worldwide and reachable from the internet.

**NAT** (Network Address Translation) lets a whole home share **one** public address. Your router rewrites the sender address of every outgoing packet to its own public IP, remembers who asked, and sends the replies back to the right device:

```
Laptop 192.168.1.37:51000 ──▶ Router rewrites to 203.0.113.45:40001 ──▶ Website
Laptop 192.168.1.37:51000 ◀── Router remembers: 40001 = the laptop  ◀── Reply
```

A side effect: devices **outside** can't start connections to devices inside, unless you set up **port forwarding**. That protects home devices, and it's why you should forward ports only when you really need to. VirtualBox's **NAT** mode does exactly the same thing for each VM: all of them have `10.0.2.15` behind their own little virtual router at `10.0.2.2`.

**IPv6** solves the shortage differently: 128-bit addresses like `2001:db8::1`, enough for every device to have a public address. Most home connections already have it alongside IPv4. You'll meet IPv6 properly in Level 1.

### Ports and protocols

An IP address finds the **computer**. A **port** (a number from 1 to 65535) finds the **program** on it. A connection is described by both: `192.168.56.10:22` is the SSH server on `lab-ubu-01`.

Two transport protocols carry almost everything:

| | TCP | UDP |
|---|---|---|
| Connection | Set up first (a "handshake"), then data | Just send |
| Delivery | Guaranteed, in order, resent if lost | Best effort, no resending |
| Used for | Web, SSH, RDP, email, file transfer | DNS, video calls, games, DHCP, time sync |
| Like | A phone call | Postcards |

Ports to know by heart:

| Port | Protocol | Service |
|---|---|---|
| 22 | TCP | SSH |
| 25, 587 | TCP | Email between servers / from mail apps |
| 53 | UDP and TCP | DNS |
| 67, 68 | UDP | DHCP |
| 80 | TCP | HTTP (web, unencrypted) |
| 123 | UDP | NTP (time sync) |
| 443 | TCP (and UDP for HTTP/3) | HTTPS (web, encrypted) |
| 445 | TCP | SMB: Windows file sharing |
| 3389 | TCP and UDP | RDP |

**ICMP** is a third protocol, with no ports: it carries control messages like "destination unreachable" and the echo request and reply that `ping` uses.

### Layers: a map for troubleshooting

Networking is described in **layers**, each relying on the one below. The full OSI model has seven; this simplified version is enough to troubleshoot:

| Layer | What it does | Example | Check with |
|---|---|---|---|
| **Physical / link** | Cables, Wi-Fi, MAC addresses | Is the cable in? Is Wi-Fi connected? | Link lights, `ip link`, adapter status |
| **Network** | IP addresses, routing | Does the PC have an IP and a gateway? | `ip a`, `ipconfig`, `ping` the gateway |
| **Transport** | TCP and UDP ports | Is port 443 reachable? | `Test-NetConnection -Port`, `nc -zv` |
| **Application** | DNS, HTTP, SSH, RDP | Does the name resolve? Does the site answer? | `nslookup`, `curl`, the browser |

The rule: **start at the bottom.** If there's no IP address, there's no point testing DNS.

### What happens when you open a website

You type `https://www.example.com` and press Enter. In about a second:

1. **DNS.** The browser needs an IP. It checks its cache, then asks the OS, which asks the DNS server from DHCP (your router), which asks the internet if needed. Answer: `203.0.113.80`.
2. **Routing decision.** Is `203.0.113.80` in my network `192.168.1.0/24`? No → send to the gateway `192.168.1.1`.
3. **ARP.** "Who has `192.168.1.1`?" The router answers with its MAC address.
4. **TCP connection.** Your computer sends a connection request to `203.0.113.80:443` from a random port like `51000`. The router **NATs** it to its public IP and sends it to your provider.
5. **Routing across the internet.** Each router along the way looks at the destination and passes the packet to the next one. `traceroute` shows these **hops**.
6. **TLS.** Browser and server agree on encryption, and the server proves with a **certificate** that it really is `www.example.com`. That's the padlock.
7. **HTTP.** The browser sends `GET /`, the server replies with the page, the browser asks for images, styles and scripts, and draws the page.

Every step can fail, and every step has a command to check it. That's the rest of this lesson.

### Your home network and Wi-Fi

Log in to your router's admin page (usually `http://192.168.1.1` or `http://192.168.0.1`, see the sticker underneath). Things worth finding there:

| Setting | What it is | Good practice |
|---|---|---|
| **WAN / Internet status** | Your **public** IP from the provider | Compare it with the router's LAN IP |
| **LAN / DHCP** | The home network range, DHCP pool and lease list | The lease list shows every connected device: do you know them all? |
| **Wi-Fi name (SSID) and security** | WPA2 or WPA3, the password | **WPA3** or **WPA2-AES**. Never WEP, never "open" |
| **2.4 GHz / 5 GHz / 6 GHz** | Frequency bands | 2.4 GHz reaches further through walls but is slower and crowded. 5 and 6 GHz are faster, with shorter range |
| **Guest network** | A separate Wi-Fi with no access to your devices | Use it for visitors and smart-home gadgets |
| **Port forwarding / UPnP** | Holes from the internet into your home | Keep forwarding off unless needed. Turn **UPnP off** if you don't need it |
| **Firmware** | The router's own software | Update it: routers are a favourite target |
| **Admin password** | Password for this page | Change it from the default |

> **Don't change settings you don't understand on the router your family relies on.** Look, write down and take screenshots. Your lab is the place to break things.

---

## Step-by-step guide

### The commands, Linux and Windows side by side

| Job | Linux | Windows (Command Prompt or PowerShell) |
|---|---|---|
| Addresses on each adapter | `ip a` (short: `ip -br a`) | `ipconfig` |
| Everything, incl. MAC, DHCP, DNS servers | `ip a` + `resolvectl status` | `ipconfig /all` |
| Routing table, default gateway | `ip route` | `route print` or `Get-NetRoute` |
| Neighbours (ARP cache) | `ip neigh` | `arp -a` |
| Reachability | `ping -c 4 host` | `ping host` |
| Path through routers | `tracepath host`, or `traceroute host` (`sudo apt install traceroute`) | `tracert host` |
| Ping and traceroute combined, live | `mtr host` (`sudo apt install mtr-tiny`) | `pathping host` |
| DNS lookup | `dig name`, `dig +short name`, `resolvectl query name` | `nslookup name`, `Resolve-DnsName name` |
| Is a TCP port open? | `nc -zv host port` | `Test-NetConnection host -Port port` |
| Connections and listening ports | `ss -tun`, `sudo ss -tulpn` | `netstat -an`, `Get-NetTCPConnection` |
| Fetch a web page's headers | `curl -I https://host` | `curl.exe -I https://host` |
| Renew DHCP | `sudo networkctl renew enp0s3` (Ubuntu Server) or `sudo nmcli device reapply enp0s3` (Desktop) | `ipconfig /release` then `ipconfig /renew` |
| Clear DNS cache | `resolvectl flush-caches` | `ipconfig /flushdns` |

Official references: [`ping` (Windows)](https://learn.microsoft.com/windows-server/administration/windows-commands/ping) · [`tracert`](https://learn.microsoft.com/windows-server/administration/windows-commands/tracert) · [`arp`](https://learn.microsoft.com/windows-server/administration/windows-commands/arp) · [`Test-NetConnection`](https://learn.microsoft.com/powershell/module/nettcpip/test-netconnection) · [`man ping`](https://manpages.ubuntu.com/manpages/noble/en/man8/ping.8.html) · [`man tracepath`](https://manpages.ubuntu.com/manpages/noble/en/man8/tracepath.8.html) · [`man mtr`](https://manpages.ubuntu.com/manpages/noble/en/man8/mtr.8.html) · [`man ss`](https://manpages.ubuntu.com/manpages/noble/en/man8/ss.8.html)

On macOS: `ifconfig` or `ipconfig getifaddr en0`, `netstat -rn`, `ping`, `traceroute`, `dig`, `nc`.

### Reading the output

**`ip -br a` on `lab-ubu-01`:**

```
lo        UNKNOWN  127.0.0.1/8 ::1/128
enp0s3    UP       10.0.2.15/24 fe80::a00:27ff:fe12:3456/64
enp0s8    UP       192.168.56.10/24 fe80::a00:27ff:fe65:4321/64
```

`enp0s3` is the NAT adapter, `enp0s8` the Host-only adapter. `/24` is the mask. `fe80::` addresses are IPv6 **link-local** addresses that every adapter gives itself.

**`ip route`:**

```
default via 10.0.2.2 dev enp0s3 proto dhcp metric 100     ← the gateway: everything else goes here
10.0.2.0/24 dev enp0s3 proto kernel scope link              ← NAT network: direct
192.168.56.0/24 dev enp0s8 proto kernel scope link          ← Host-only network: direct
```

**`ping`:**

```
64 bytes from 192.168.56.20: icmp_seq=1 ttl=128 time=0.61 ms
```

`time` is the round trip. Inside a LAN: under 1–2 ms. To a website in your country: 5–30 ms. Across an ocean: 80–200 ms. `ttl` starts at 64 on Linux and 128 on Windows and drops by one at every router, so it even hints at the OS on the other end.

**`tracert` / `traceroute`:** one line per router (hop), with three timings. A line of `* * *` means that router didn't answer, which is normal: many routers ignore these probes. It's only a problem when **every** line after a certain hop is `* * *` and the destination is never reached.

**`dig +short`** prints only the answer. Without `+short`, look at the **ANSWER SECTION**, the **TTL** (the number after the name), and **SERVER** at the bottom, which shows which DNS server answered.

### Troubleshooting "no internet": the ladder

Climb from the bottom. Each step that **works** proves everything below it. The first step that **fails** shows where the problem is.

| Step | Test | If it fails, the problem is… |
|---|---|---|
| 1. Link | Cable plugged in? Wi-Fi connected? Adapter **up** in `ip -br a` / `ipconfig`? | Cable, Wi-Fi, driver, the VM's "Cable connected" box |
| 2. Address | Do I have an IP in the right range? Not `169.254.x.x`? | DHCP: router, DHCP server, wrong VLAN or Wi-Fi |
| 3. Myself | `ping 127.0.0.1` and `ping` my own IP | The network stack on this computer (rare) |
| 4. Gateway | `ping <gateway>` (from `ip route` / `ipconfig`) | Local network: switch, Wi-Fi, wrong mask or gateway |
| 5. Internet by IP | `ping 1.1.1.1` or `ping 8.8.8.8` | The router or the provider: check the router's WAN status |
| 6. Internet by name | `ping example.com` / `nslookup example.com` | **DNS**: wrong or unreachable DNS server |
| 7. The service | `curl -I https://example.com` / `Test-NetConnection example.com -Port 443` | The website, a firewall or a proxy, not "the internet" |

Write down what you tested and the result, at every step. That becomes the ticket (0O1), and it saves the next person from repeating your work.

### Drawing a network diagram

A good diagram answers "what's connected to what, and with which addresses" at a glance. Include:

- every **network** as a box or line, labelled with its range (`192.168.56.0/24`) and its purpose (*Host-only lab*);
- every **device**: name, IP, and role (router, host, server, workstation);
- **gateways** and **DNS servers** for each network;
- connections to the **internet** and any **port forwarding**;
- a **legend** and the **date** of the last update.

Any tool works: [draw.io](https://app.diagrams.net/), a whiteboard photo, or ASCII art like the one at the top of this lesson. Never put real passwords or your home's public IP in a diagram you publish.

---

## Practice

> Take a snapshot of `lab-ubd-01` (or `lab-win-01`) before Task 6, where you'll break its network on purpose.

### Task 1: Your host's network

1. On your **host**, find with commands (not the settings window): IP address, mask, gateway, DNS servers, and the MAC address of the adapter you use for the internet. Windows: `ipconfig /all`. Linux: `ip a`, `ip route`, `resolvectl status`. macOS: see the [commands table](#the-commands-linux-and-windows-side-by-side).
2. Is your address **private** or **public**? Which private range is it in?
3. Find your **public IP**: on the router's admin page (WAN or Internet status), or by searching "what is my IP" in your search engine. Compare it with your host's IP. Why are they different?
4. Run `ip neigh` / `arp -a`. Which entry is your router? How do you know?
5. If you can log in to your router: find the DHCP lease list, the Wi-Fi security mode (WPA2 or WPA3?) and whether UPnP is on. Look, don't change. Take screenshots for your notes.
6. On your phone, find its IP on the home Wi-Fi (Wi-Fi settings → your network → details). Is it in the same network as your host?

### Task 2: Your lab's network

1. Fill in this table for every machine, using commands on each:

   | Machine | Adapter | IP / prefix | Gateway | DNS server | MAC | Static or DHCP? |
   |---|---|---|---|---|---|---|
   | Host | Wi-Fi/Ethernet | | | | | |
   | Host | VirtualBox Host-only | | — | — | | |
   | lab-ubu-01 | NAT | | | | | |
   | lab-ubu-01 | Host-only | | — | — | | |
   | lab-win-01 | NAT | | | | | |
   | lab-win-01 | Host-only | | — | — | | |
   | lab-ubd-01 | … | | | | | |

2. All VMs probably have the same NAT address, `10.0.2.15`. Why doesn't that cause a conflict? (Hint: [NAT](#public-and-private-addresses-and-nat).)
3. Look at the MAC addresses of the VMs. What do they have in common?
4. From `lab-ubu-01`, ping `lab-win-01`, then run `ip neigh`. Is `192.168.56.20` in the table now, and with which MAC? Compare it with the MAC you found on Windows.
5. On `lab-ubu-01`, run `ip route`. Which adapter does internet traffic leave through? Which one is used to reach `192.168.56.20`?

### Task 3: The ping ladder

From `lab-ubu-01`, and then from `lab-win-01`, climb the [ladder](#troubleshooting-no-internet-the-ladder):

1. `ping` the loopback, the VM's own Host-only IP, its NAT gateway (`10.0.2.2`), your host's Host-only IP (`192.168.56.1`), `1.1.1.1`, and `example.com`.
2. Note the `time` and `ttl` for each. Which are the fastest and the slowest, and why? From the `ttl` alone, can you tell which replies come from Windows and which from Linux?
3. Ping your host's Host-only IP from a VM. Does it answer? If not, which firewall is blocking it?

### Task 4: DNS

1. Look up `example.com` four ways: `dig example.com`, `dig +short example.com` (Linux), `nslookup example.com` and `Resolve-DnsName example.com` (Windows). Do they agree?
2. In `dig`'s output, find the **TTL** and the **SERVER** that answered. Run it again: did the TTL go down? Why?
3. Look up other record types: `dig example.com AAAA`, `dig example.com NS`, and `dig gmail.com MX` (or `nslookup -type=MX gmail.com`). What does each tell you?
4. Ask a different DNS server directly: `dig @1.1.1.1 example.com` and `nslookup example.com 8.8.8.8`. Same answer?
5. Which DNS server does each lab VM use by default? (`resolvectl status` on Ubuntu, `ipconfig /all` on Windows.) Where did it come from?

### Task 5: The road to a website

1. From your **host**, run `tracert example.com` (Windows) or `traceroute example.com` (Linux, macOS). Copy the output into your notes.
2. Explain each hop: which one is your router? Which ones belong to your provider (often recognisable by their names)? Where does the traffic leave your country, if it does? Where are the `* * *`, and is that a problem?
3. Run the same from `lab-ubu-01` (`tracepath example.com`). What's the first hop now, and why?
4. On `lab-ubu-01`, run `curl -v https://example.com 2>&1 | head -30`. Find in the output: the IP it connected to, the port, the TLS step, and the HTTP status line.
5. While a connection is open, look at it: in one SSH session run `ss -tn`, and find your own SSH connection: local address and port, remote address and port.
6. Now write the [7 steps of opening a website](#what-happens-when-you-open-a-website) in your own words, with **your** real addresses: your host's IP, your gateway, your DNS server, and the website's IP.

### Task 6: Break it and fix it

Ask a friend to do one of these to `lab-ubd-01` (or `lab-win-01`) while you're not looking, or do it yourself and then forget which one you chose by flipping a coin:

- untick **Cable connected** on the NAT adapter (VirtualBox → Settings → Network → Advanced);
- set a wrong DNS server, e.g. `192.0.2.53`, on the NAT connection;
- set a wrong gateway, e.g. `10.0.2.99`, on the NAT connection.

Then report "the internet doesn't work" and diagnose it with the [ladder](#troubleshooting-no-internet-the-ladder). Write down every step, its result, and the step where it failed. Fix it, and confirm the fix with the same test. Restore the snapshot if you get stuck.

### Task 7: The diagram

1. Draw your **home network and lab** in one diagram, following the [guide](#drawing-a-network-diagram): internet, router (LAN IP; public IP only in your private copy), Wi-Fi, host, phone, the two VirtualBox networks and every VM.
2. Add a short **network inventory** under it: the table from Task 2.
3. Add your **troubleshooting ladder** from Task 6 as a checklist to your lab notes.
4. Take a `0N1-done` snapshot of the VMs you changed.

### Done when

- [ ] You can explain IP address, mask, gateway, DNS server and DHCP in your own words, without notes
- [ ] You know your host's IP, gateway, DNS server and public IP, and why the public and private IPs differ
- [ ] Your network inventory table has every adapter of the host and all VMs
- [ ] You've looked up names with `dig` or `nslookup`, read the TTL, and asked a different DNS server
- [ ] You've traced the path to a website and can explain each hop
- [ ] You found and fixed a broken network with the ladder, and wrote down each step
- [ ] Your diagram shows the home network and the lab with every address, and is dated
- [ ] VMs you changed have a `0N1-done` snapshot

---

## Q&A: check yourself

1. What's the difference between a MAC address and an IP address?
2. What does `/24` mean, and how many usable addresses does a `/24` network have?
3. Are `192.168.1.50/24` and `192.168.2.50/24` on the same network? Why does it matter?
4. What is the default gateway for? What happens if it's wrong?
5. Why shouldn't a computer have two default gateways?
6. What does DNS do? Name three record types and what they hold.
7. Why can a changed DNS record take a while to reach everyone?
8. What does DHCP give a computer? What does an address starting with `169.254` tell you?
9. Name the three private IPv4 ranges. Why do they exist?
10. What does NAT do in your home router? Why can't someone on the internet connect to your laptop directly?
11. All your VMs have the address `10.0.2.15`. Why is that fine?
12. What's the difference between TCP and UDP? Give one service for each.
13. Which ports do SSH, DNS, HTTPS and RDP use?
14. `ping 1.1.1.1` works, but `ping example.com` doesn't. What's the most likely problem?
15. `ping` to a server fails, but you can open its website. How is that possible?
16. In a `tracert`, several hops show `* * *`, but the destination answers. Is there a problem?
17. List the steps when a browser opens `https://www.example.com`.
18. A user's laptop gets no internet. In what order do you check, and why that order?

## Discussion question

A small office calls you: "The internet is slow." That's all they say. What questions would you ask before touching anything? What could "slow" mean (one website, everything, only Wi-Fi, only mornings), and which tools from this lesson would you use for each case?

---

## Extra tasks for self-study

- **Port check.** From your host, check which ports are open on your VMs: `Test-NetConnection 192.168.56.10 -Port 22`, `-Port 80`, and on Linux `nc -zv 192.168.56.20 3389`. Then on each VM, see which programs listen: `sudo ss -tulpn` and `Get-NetTCPConnection -State Listen`.
- **Watch DHCP happen.** On `lab-ubd-01`, open the log (`journalctl -f`) and in another terminal disconnect and reconnect the NAT network. Find the DHCP lease in the log: which address, gateway, DNS server and lease time did it get?
- **Your own hosts file.** Add `192.168.56.10 lab-ubu-01` and `192.168.56.20 lab-win-01` to your host's hosts file (`/etc/hosts` on Linux and macOS; `C:\Windows\System32\drivers\etc\hosts` as admin on Windows). Now `ping lab-ubu-01` and `ssh lab-ubu-01` work by name. This is "DNS before DNS", and it overrides DNS: a classic cause of confusing problems.
- **mtr.** Install `mtr-tiny` and run `mtr example.com` for a minute. Which hop has the most loss or delay? Compare with `pathping` on Windows.
- **IPv6.** Does your home network have IPv6? `ip -6 a` / `ipconfig`: look for an address that doesn't start with `fe80`. Try `ping -6 example.com` and `curl -6 -I https://example.com`.
- **Wi-Fi survey.** On your phone or laptop, list the Wi-Fi networks you can see and their channels (on Windows: `netsh wlan show networks mode=bssid`). Are many neighbours on the same 2.4 GHz channel? That's often the real cause of "slow Wi-Fi".

---

## Tips and Tricks (TaT)

### Keyboard shortcuts that save time

| Shortcut or command | What it does |
|---|---|
| `Ctrl+C` | Stops `ping` on Linux (it runs forever) and shows a summary |
| `ping -t host` (Windows) | Pings forever, like Linux; `Ctrl+Break` shows statistics without stopping, `Ctrl+C` stops |
| `ping -c 4 host` (Linux) | Pings 4 times and stops, like Windows |
| `tracert -d host` / `traceroute -n host` | Skips name lookups: much faster |
| `Win+R` → `ncpa.cpl` | Network adapters on Windows |
| `ip -br a`, `ip -br l` | One line per adapter: addresses, or just up/down |

### Useful tricks

| Trick | What it does |
|---|---|
| `ping -a 192.168.56.20` (Windows) | Also shows the name of the IP, if it can resolve it |
| `curl -I https://site` | Is the web server up, and what does it answer? Faster than a browser, and no cache |
| `Test-NetConnection site -Port 443 -InformationLevel Detailed` | Tests DNS, route and port in one go on Windows |
| `dig +trace example.com` | Shows the whole DNS chain from the root servers down, like the diagram in [DNS](#dns-names-to-addresses) |
| `nslookup` then `server 1.1.1.1` | Interactive mode, switching DNS servers to compare answers |
| `ipconfig /displaydns` | What Windows has in its DNS cache right now |
| `ip -s link` | Packet and error counters per adapter: rising errors point to a bad cable or driver |
| Ping with a bigger packet: `ping -s 1400` (Linux) / `ping -l 1400` (Windows) | Small pings work but big transfers fail? Suspect MTU problems, common with VPNs |

### Fun facts

- **The first message on the internet's ancestor was "LO".** In October 1969, a student at UCLA tried to type `LOGIN` to a computer at Stanford over ARPANET. The system crashed after two letters.
- **`ping` is named after sonar.** Mike Muuss wrote it in 1983, naming it after the sound a submarine's sonar makes. The "Packet InterNet Groper" expansion came later.
- **The internet has 13 root DNS server names**, `a.root-servers.net` to `m.root-servers.net`, but they're served by well over a thousand machines around the world, all sharing the same addresses through a technique called anycast.
- **IPv4 ran out years ago.** The central pool of IPv4 addresses was officially used up in February 2011. Today addresses are bought and sold between companies, and NAT is the reason the internet still works.
- **`traceroute` is a clever hack.** Van Jacobson wrote it in 1987. It sends packets with a TTL of 1, then 2, then 3… Each router that drops a packet because its TTL ran out sends back an error, revealing itself. Nobody designed routers to be traced, it just works.
- **VirtualBox network cards have a family name.** VirtualBox gives its virtual network cards MAC addresses starting with `08:00:27`. The first half of a MAC identifies the manufacturer, so you can often spot a VM on a network by its MAC alone.

### Just for fun

- **How far is the website?** Light in fibre travels about 200 km per millisecond. Take the ping time to a site, divide by two (it's a round trip), multiply by 200: that's the maximum distance in km. Try `ping` to sites in different countries and see if the numbers make sense.
- **127.0.0.1 is home.** There's an old joke on admin T-shirts: "There's no place like 127.0.0.1." Now you get it.
- **Count the hops.** Trace sites on different continents. How many hops to a site in your country? To one across an ocean? Where does the big jump in time happen? That's usually the undersea cable.
- **Who makes your devices?** Look at the MAC addresses in your router's DHCP list, or in `arp -a`. The first six characters identify the manufacturer, and you can look them up in the IEEE's public registry by searching for "IEEE OUI". Can you name every device in your home now?

### Tip: say it in an interview

Interviewers love candidates with a home lab, but only if they can talk about it. Use your lab as experience: say clearly that it's **your lab**, never pretend it was a production system, and talk about what went wrong and how you fixed it. Problems you solved are worth more than steps you followed.

Use this structure for every answer: **what the task was → what you did → what you learned or would do differently**. Below are typical questions for this lesson, with example answers. Rewrite them in your own words, with your own details: what really happened in *your* lab.

| They ask | You can say |
|---|---|
| "What happens when you type a website address in a browser?" | "DNS resolves the name to an IP, the computer sees it isn't on its own network and sends it to the default gateway, the router NATs it to the public IP, routers along the way forward it, then TCP to port 443, TLS with the certificate, and the HTTP request. I traced this from my own laptop and can show the hops." |
| "A user says the internet doesn't work. What do you do?" | "I go bottom-up: link, IP address, ping the gateway, ping a public IP, then a name, then the specific service. Each step that works rules out everything below it. I practised this on a lab VM where someone broke the network on purpose: it turned out to be a wrong DNS server, found at the 'IP works, name doesn't' step." |
| "What's the difference between TCP and UDP?" | "TCP sets up a connection and guarantees delivery in order: SSH, HTTPS, RDP. UDP just sends, faster but without guarantees: DNS lookups, video calls, DHCP." |
| "What does a 169.254 address mean?" | "The computer didn't get a reply from a DHCP server and gave itself an address. So I'd look at DHCP: the cable or Wi-Fi, the DHCP server, or the network the port is on." |
| "What's NAT?" | "It lets many devices with private addresses share one public IP. The router rewrites the source address and remembers which connection belongs to whom. VirtualBox does the same: all my VMs have 10.0.2.15 behind their NAT, without conflict." |
| "How do you document a network?" | "A diagram with every network and its range, devices with IPs and roles, gateways and DNS servers, and a date. Plus an inventory table. I keep both for my lab and update them after every change." |

> **Show, don't just tell.** Put your network diagram (without your public IP) and your troubleshooting ladder in your lab repository. A clear diagram says more about you than a list of buzzwords.

---

## Troubleshooting

### Commands

| Problem | Likely cause and fix |
|---|---|
| `traceroute: command not found` | Not installed. Use `tracepath`, or `sudo apt install traceroute` |
| `dig: command not found` | Install it: `sudo apt install bind9-dnsutils` (on older releases `dnsutils`), or use `resolvectl query` |
| `ifconfig: command not found` on Ubuntu | It's old and not installed by default. Use `ip a` |
| `ping` on Linux never stops | That's normal. `Ctrl+C`, or use `ping -c 4` |
| `tracert` takes forever | It looks up a name for every hop. Use `tracert -d` |
| Every hop after the first shows `* * *` in a VM | VirtualBox NAT doesn't pass the probes `traceroute` uses by default. Try `traceroute -I` (ICMP, needs `sudo`), or trace from your host instead |

### Results

| Problem | Likely cause and fix |
|---|---|
| `ping` to a Windows machine times out, but RDP works | Windows blocks ping by default. Enable the ICMP rule ([0W1](0W1%20Windows%20Basics.md#allow-ping)) |
| `ping` to a website fails, but the website opens | Many servers and firewalls drop ping. Test the real service: `curl -I`, `Test-NetConnection -Port 443` |
| Names don't resolve, IPs work | DNS. Check which DNS server you use (`resolvectl status`, `ipconfig /all`), test it with `nslookup name server-ip`, try `1.1.1.1` |
| One website has an old address | DNS cache. `ipconfig /flushdns`, `resolvectl flush-caches`, and check the hosts file |
| `169.254.x.x` address | No answer from DHCP: check the Wi-Fi or cable, restart the router, `ipconfig /renew` |
| Internet works on the host but not in a VM | The VM's NAT adapter: *Cable connected* unticked, adapter disabled, or a gateway set on the Host-only adapter |
| Internet stopped in a VM after you configured the Host-only adapter | A second default gateway or DNS on the Host-only adapter. Remove them (`ip route` must show one `default`) |
| "IP address conflict" | Two devices with the same static IP, or a static IP inside the DHCP range. Keep static IPs outside the DHCP pool |

### Home network

| Problem | Likely cause and fix |
|---|---|
| Can't open the router's admin page | Wrong address: use the **gateway** from `ipconfig`/`ip route`. Use `http://`, not `https://`, on older routers |
| Don't know the router password | Check the sticker on the router. If changed and lost, a factory reset is the only way. **Don't** do that on the family router without a plan: it erases the Wi-Fi settings |
| Wi-Fi slow, cable fast | Distance, walls, or crowded 2.4 GHz channels. Try 5 GHz, move closer, or change the channel |

---

## Answer key (for mentors)

1. A MAC address identifies a network card and is used for delivery inside one local network. An IP address identifies a computer on a network and is used end to end, between networks. The MAC stays the same; the IP changes when the device moves.
2. The first 24 bits are the network part (mask `255.255.255.0`). 256 addresses, of which 254 are usable (`.0` is the network, `.255` broadcast).
3. No: the first three numbers differ (`192.168.1` vs `192.168.2`). They can only reach each other through a router.
4. It's the router that traffic for all other networks is sent to. If it's wrong, the local network works but nothing outside it does.
5. Traffic for the internet could be sent through a network that has no way out, and behaviour becomes unpredictable. One default gateway; other networks get specific routes.
6. It translates names into IP addresses (and more). A: IPv4 address; AAAA: IPv6 address; CNAME: alias; MX: mail servers; NS: name servers of the domain.
7. Answers are cached for their TTL by resolvers and clients; until it expires, they keep the old answer.
8. IP address, mask, default gateway, DNS servers and a lease time. `169.254.x.x` means no DHCP server answered.
9. `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. There aren't enough public IPv4 addresses for all devices; private ranges can be reused in every network and are never routed on the internet.
10. It translates the private addresses of all home devices to the one public IP and back. Incoming connections that no device asked for have no entry in the NAT table, so the router doesn't know where to send them (unless port forwarding is set up).
11. Each VM has its own separate NAT network behind its own virtual router; they never see each other on it.
12. TCP: a connection with guaranteed, ordered delivery (SSH, HTTPS, RDP). UDP: no connection, no guarantees, less overhead (DNS, DHCP, video calls).
13. SSH 22, DNS 53, HTTPS 443, RDP 3389.
14. DNS: the IP route works, name resolution doesn't.
15. The server or a firewall on the way drops ICMP, but allows TCP 443.
16. No. Those routers don't answer the probes, but they still forward traffic. It's only a problem if the destination is never reached.
17. DNS lookup → routing decision (not local, so to the gateway) → ARP for the gateway's MAC → TCP connection to port 443 (NAT at the router) → routing across the internet → TLS handshake with certificate → HTTP request and response.
18. Bottom-up: link, IP address, gateway, internet by IP, then by name, then the service. Each layer depends on the ones below, so a failure low down explains everything above it, and you don't waste time testing DNS when there's no IP.

**Discussion:** good questions: all websites or one? All users or one? Wired and Wi-Fi, or only Wi-Fi? Since when, and at certain times? What changed recently? Then: one site slow → DNS, `curl` timing, that site's own status; everything slow for everyone → `ping` and `mtr` to the gateway and outside, check the router's WAN and the provider, someone downloading big files; Wi-Fi only → signal, channel congestion, 2.4 vs 5 GHz; certain times → shared bandwidth, backups or updates running then. Measure before and after, and write it down.
