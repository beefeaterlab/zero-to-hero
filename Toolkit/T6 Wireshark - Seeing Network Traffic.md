# T6 · Wireshark: Seeing Network Traffic

> 🚧 **Work in progress.** This guide is a draft under review. Content and steps may still change.

| | |
|---|---|
| **Type** | Toolkit guide · [all Toolkit guides](README.md) |
| **When** | After [0N1](../0%20-%20Trainee/0N1%20How%20Networks%20Work.md), and throughout the Networking track in Levels 1 and 2. Pairs with `tcpdump` in [EL6](../Extra%20Labs/EL6%20A%20Router%20VM%20and%20a%20Small%20Office%20Network.md) |
| **Time** | 1–1.5 hours |
| **You will need** | Your host, `lab-ubu-01` on the Host-only network |

## Why this tool

0N1 explained what happens when you open a website: DNS, a TCP connection, a request. **Wireshark** lets you **see** it, packet by packet. When a network problem makes no sense, a capture shows what is really sent and what never arrives. Network, security and support engineers all use it.

> **Capture only networks you own or are allowed to monitor.** Your home lab is fine. Capturing other people's traffic at work, in a café or on a shared network without permission can break the law and company policy.

### What you will have at the end

- Wireshark installed, able to capture on your host.
- Captures of the basics you learned in 0N1: ARP, ping, DNS, a TCP handshake, a plain HTTP request, and an encrypted HTTPS one.
- The filters you'll use most, and a way to capture what a VM sends through VirtualBox NAT.

---

## Step 1: Install

Download from the official site: [wireshark.org/download.html](https://www.wireshark.org/download.html).

| Host | How |
|---|---|
| **Windows** | The installer. Let it install **Npcap** (the capture driver) too |
| **macOS** | The `.dmg` for your chip. Also run the included **Install ChmodBPF** package, so you can capture without admin rights |
| **Ubuntu / Debian** | `sudo apt install wireshark`. When asked **Should non-superusers be able to capture packets?**, answer **Yes**. Then `sudo usermod -aG wireshark $USER`, and log out and in |

Don't run Wireshark as administrator or root: it's a large program that reads untrusted data from the network. The steps above give capture rights without it.

## Step 2: Your first capture

1. Start Wireshark. The start page lists the host's interfaces with a small live graph of traffic on each.
2. Double-click the **VirtualBox Host-Only** adapter (Windows: *VirtualBox Host-Only Network*; Linux: `vboxnet0`; macOS: `vboxnet0`).
3. In a terminal: `ping -c 4 192.168.56.10` (Windows: `ping 192.168.56.10`).
4. Stop the capture (red square).

The screen has three parts: the **packet list** (one line per packet), **packet details** (the layers of the selected packet, from Ethernet to ICMP) and **packet bytes**. Click a ping packet and open each layer in the details: that's the layer model from 0N1, for real.

## Step 3: Filters

Type a **display filter** in the bar above the list and press Enter. The bar turns green when the filter is valid.

| Filter | Shows |
|---|---|
| `icmp` | Ping |
| `arp` | Who-has / is-at: finding a MAC address for an IP |
| `dns` | Name lookups and answers |
| `dhcp` | Getting an address: Discover, Offer, Request, ACK |
| `tcp.port == 22` | SSH |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Only the first packet of every new TCP connection |
| `ip.addr == 192.168.56.10` | Everything to or from one machine |
| `http` | Plain, unencrypted web traffic |
| `tls.handshake.type == 1` | The start of every HTTPS connection |
| `!(arp or dns)` | Everything **except** ARP and DNS: hide the noise |

**Display filters** hide packets after capturing. **Capture filters** (in the capture options, with a different syntax, such as `host 192.168.56.10`) decide what is saved at all. Use them for long captures on busy interfaces.

## Step 4: See what you learned in 0N1

Capture on the Host-only adapter for each exercise.

1. **ARP.** On the host, clear the ARP entry for the VM (Windows admin: `arp -d 192.168.56.10`; Linux: `sudo ip neigh flush dev vboxnet0`), then ping it. Filter `arp`: the host asks *Who has 192.168.56.10?*, the VM answers with its MAC.
2. **TCP handshake.** Start a capture, run `ssh lab-ubu-01`, log out. Filter `tcp.port == 22`. Find the three packets **SYN**, **SYN-ACK**, **ACK**. Then the SSH packets: you can see that data flows, but not what it is, because SSH is encrypted.
3. **Statistics.** **Statistics → Conversations**: who talked to whom, how much. **Statistics → Protocol Hierarchy**: which protocols were in the capture.

## Step 5: Capture what a VM sends to the internet

Traffic through VirtualBox **NAT** never appears on a host interface that Wireshark can see as raw packets. Two ways to see it:

**A. Capture inside the VM with `tcpdump`, analyse on the host:**

```bash
# on lab-ubu-01
sudo tcpdump -i enp0s3 -w ~/web.pcap
# in a second SSH session: curl -s http://archive.ubuntu.com/ubuntu/ > /dev/null; curl -s https://ubuntu.com > /dev/null
# then stop tcpdump with Ctrl+C
```

```
# on the host
scp lab-ubu-01:~/web.pcap .
```

Open `web.pcap` in Wireshark (**File → Open**).

**B. Let VirtualBox record the adapter** (VM powered off):

```bash
VBoxManage modifyvm lab-ubu-01 --nic-trace1 on --nic-trace-file1 /path/to/nat-trace.pcap
# start the VM, do your test, shut it down, then:
VBoxManage modifyvm lab-ubu-01 --nic-trace1 off
```

Turn it off afterwards: the file grows with every packet.

**What to look at in the capture:**

1. `dns`: the questions for `archive.ubuntu.com` and `ubuntu.com`, and the IP addresses in the answers.
2. `http`: the plain HTTP request. Right-click it → **Follow → TCP Stream**: you can read the whole request and the response. This is why passwords must never travel over plain HTTP.
3. `tls.handshake.type == 1`: the HTTPS connection. Open **Transport Layer Security → Handshake → Extension: server_name**: the **name** of the site is visible, but nothing after that. Follow the stream: unreadable. That's encryption.

---

## Check that it works

- [ ] You can capture on the Host-only adapter without running Wireshark as admin.
- [ ] You found an ARP request and reply, and the three packets of a TCP handshake.
- [ ] You read a plain HTTP request with **Follow TCP Stream**, and showed that an HTTPS one can't be read.
- [ ] You know the difference between a display filter and a capture filter.
- [ ] Your notes have a short page "Wireshark filters I use", with the ones from Step 3.

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| Right-click a field in the details → **Apply as Filter** | Builds the filter for you: the easiest way to learn the syntax |
| **View → Time Display Format → Seconds Since Previous Displayed Packet** | Shows delays between packets: slow DNS, slow server answers |
| **Statistics → I/O Graphs** | Traffic over time |
| **File → Export Specified Packets** | Save only the filtered packets, for a ticket or a colleague |
| **Edit → Preferences → Name Resolution** | Turn MAC and IP name resolution on or off |
| `tshark` (installed with Wireshark) | The command-line version: `tshark -i vboxnet0 -Y dns` |
| Captures can contain passwords and personal data | Treat `.pcap` files like secrets: don't attach them to public tickets |

### Fun facts

- **Wireshark used to be called Ethereal.** Gerald Combs started it in 1998; it was renamed Wireshark in 2006 when he changed employers and couldn't take the trademark with him.
- **The `.pcap` format is older than Wireshark.** It comes from `tcpdump` and the `libpcap` library from the late 1980s and early 1990s, and almost every network tool can still read it.
- **Wireshark understands thousands of protocols,** from everyday ones like DNS to industrial machine protocols and the messages of old game consoles.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "How would you troubleshoot an application that connects slowly?" | "After the basics, a packet capture: is the DNS answer slow, does the TCP handshake complete, how long until the server answers? In my lab I've captured DNS lookups, TCP handshakes and TLS connections, so I know what normal looks like." |
| "What can you see in HTTPS traffic?" | "The IP addresses, ports, timing and amount of data, and usually the site name from the TLS handshake. Not the URL path or the content. I compared plain HTTP and HTTPS captures in my lab." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| No interfaces listed (Linux) | Not in the `wireshark` group yet: log out and in. Check with `groups` |
| No interfaces listed (Windows) | Npcap isn't installed or its service stopped. Reinstall Wireshark with Npcap |
| The Host-only adapter shows no packets | The VM isn't running, or you're capturing on another adapter. Watch the live graphs on the start page while you ping |
| No VM internet traffic in the capture | It goes through VirtualBox NAT. Use Step 5 |
| The filter bar is red | Syntax error. Common: `ip.addr = x` instead of `ip.addr == x`, or a capture-filter syntax in the display filter bar |
| Huge captures, Wireshark slow | Use a capture filter, or capture for a shorter time |

## Official documentation

- [Wireshark download](https://www.wireshark.org/download.html) · [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) · [Installing on Linux and Unix](https://www.wireshark.org/docs/wsug_html_chunked/ChBuildInstallUnixInstallBins.html)
- [Building display filters](https://www.wireshark.org/docs/wsug_html_chunked/ChWorkBuildDisplayFilterSection.html) · [Display filter reference](https://www.wireshark.org/docs/dfref/) · [Capture filters](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureFilterSection.html) · [Following streams](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvFollowStreamSection.html) · [Conversations](https://www.wireshark.org/docs/wsug_html_chunked/ChStatConversations.html)
- [Wireshark wiki: capture setup](https://wiki.wireshark.org/CaptureSetup) · [Display filters](https://wiki.wireshark.org/DisplayFilters) · [Npcap](https://npcap.com/)
- VirtualBox: [`VBoxManage modifyvm`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-modifyvm) (`--nic-trace`) · Ubuntu: [`tcpdump(8)`](https://manpages.ubuntu.com/manpages/noble/en/man8/tcpdump.8.html)
