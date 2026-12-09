# EL6 · A Router VM and a Small Office Network

> 🚧 **Work in progress.** This lab is a draft under review. Content, commands and tasks may still change.

| | |
|---|---|
| **Type** | Extra lab (optional) · [all extra labs](README.md) |
| **Best time** | After [0N1](../0%20-%20Trainee/0N1%20How%20Networks%20Work.md), before Level 1 networking. Easier with a template from [EL4](EL4%20Templates%20and%20Linked%20Clones.md) |
| **Time** | 3–4 hours |
| **You will need** | 2 GB of free memory for two small VMs, the Ubuntu Server template (EL4) or ISO |

## The problem

In 0N1 you learned what a gateway, DHCP, DNS and NAT are, but VirtualBox did all of them for you, invisibly. In a real office they're done by a **router** that someone configures and troubleshoots. In this lab **you** are that someone: you build a Linux router VM that gives a small "office" network its addresses, its DNS, its way to the internet, and a firewall.

### What you will have at the end

```
                 Internet
                    │
          ┌─────────┴─────────┐
          │  VirtualBox NAT   │  10.0.2.2
          └─────────┬─────────┘
                    │ enp0s3: 10.0.2.15 (DHCP)  ── "WAN"
          ┌─────────┴─────────┐
          │    lab-rtr-01     │  enp0s8: 192.168.56.30 ── Host-only, management from your host
          │ Ubuntu Server     │
          │ nftables, dnsmasq │
          └─────────┬─────────┘
                    │ enp0s9: 10.10.10.1/24     ── "LAN"
      ══════════════╪═══════════ Internal network "office-lan"
                    │
          ┌─────────┴─────────┐
          │    lab-ofc-01     │  10.10.10.1xx (DHCP from the router)
          │ office client     │  no other network: everything goes through the router
          └───────────────────┘
```

- **`lab-rtr-01`**: routing (IP forwarding), NAT to the internet, DHCP and DNS for the office, and a firewall.
- **`lab-ofc-01`**: a client that only sees the office network.
- The ability to troubleshoot it hop by hop, with `tcpdump` on the router.

---

## How it works

| Job | On a home router | On `lab-rtr-01` |
|---|---|---|
| Two or more networks | WAN port and LAN ports | Three virtual network adapters |
| **Routing**: pass packets between networks | Always on | Linux does it when `net.ipv4.ip_forward = 1` |
| **NAT**: many private addresses behind one public one | "Masquerading" to the provider's address | An `nftables` rule: `masquerade` on the WAN adapter |
| **DHCP**: give clients an IP, mask, gateway and DNS | Built-in | `dnsmasq` |
| **DNS**: answer or forward name lookups | Built-in, forwards to the provider | `dnsmasq`, forwarding to Ubuntu's own resolver |
| **Firewall**: what may pass | Usually "everything out, nothing in" | `nftables` rules with a default **drop** |

**VirtualBox Internal network.** A network that exists only between VMs attached to the same name (`office-lan`). The host isn't on it, and VirtualBox gives it no DHCP, no gateway and no internet: exactly what you want for a network behind your own router.

**The office domain.** The router hands out the DNS domain `office.home.arpa`. The `home.arpa` domain is reserved for home networks (RFC 8375), so it never clashes with a real domain on the internet.

---

## Steps

### Step 1: Create the two VMs

**The router**, a linked clone of the template from EL4 (or a fresh Ubuntu Server install with OpenSSH):

```bash
VBoxManage clonevm tpl-ubu-2404 --snapshot base --options link --name lab-rtr-01 --register
VBoxManage modifyvm lab-rtr-01 --memory 512 --cpus 1 --groups "/lab" \
  --nic1 nat \
  --nic2 hostonly --host-only-adapter2 vboxnet0 \
  --nic3 intnet --intnet3 office-lan
```

On a **Windows host**, the Host-only adapter is called `"VirtualBox Host-Only Ethernet Adapter"`; check the name with `VBoxManage list hostonlyifs`.

**The client**, with **only** the Internal network:

```bash
VBoxManage clonevm tpl-ubu-2404 --snapshot base --options link --name lab-ofc-01 --register
VBoxManage modifyvm lab-ofc-01 --memory 1024 --cpus 1 --groups "/lab" \
  --nic1 intnet --intnet1 office-lan --nic2 none
```

Start only the router for now.

### Step 2: Give the router its addresses

Log in at the router's VM window, set its name, and replace its Netplan configuration:

```bash
sudo hostnamectl set-hostname lab-rtr-01
ip -br link                                 # expect enp0s3, enp0s8, enp0s9
sudo mkdir -p ~/netplan-backup && sudo mv /etc/netplan/*.yaml ~/netplan-backup/
sudo tee /etc/netplan/01-router.yaml > /dev/null <<'EOF'
network:
  version: 2
  ethernets:
    enp0s3:                     # WAN: VirtualBox NAT
      dhcp4: true
    enp0s8:                     # management: Host-only
      addresses: [192.168.56.30/24]
    enp0s9:                     # LAN: office-lan
      addresses: [10.10.10.1/24]
EOF
sudo chmod 600 /etc/netplan/01-router.yaml
sudo netplan apply
ip -br a
```

If the folder `/etc/cloud/` exists, stop cloud-init from rewriting the network on reboot:

```bash
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

From now on you can work over SSH from your host: `ssh youruser@192.168.56.30`.

### Step 3: Turn on routing

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-router.conf
sudo sysctl --system | grep ip_forward
```

### Step 4: NAT and firewall with nftables

```bash
sudo apt install -y nftables
sudo tee /etc/nftables.conf > /dev/null <<'EOF'
#!/usr/sbin/nft -f
# lab-rtr-01: firewall and NAT for the office network
flush ruleset

define WAN  = "enp0s3"
define MGMT = "enp0s8"
define LAN  = "enp0s9"

table inet filter {
    chain input {                        # traffic TO the router itself
        type filter hook input priority filter; policy drop;
        ct state established,related accept
        iif "lo" accept
        icmp type echo-request accept    # ping
        iifname $MGMT tcp dport 22 accept               # SSH, only from the management network
        iifname $LAN udp dport { 53, 67 } accept        # DNS and DHCP for the office
        iifname $LAN tcp dport 53 accept
    }
    chain forward {                      # traffic THROUGH the router
        type filter hook forward priority filter; policy drop;
        ct state established,related accept
        iifname $LAN oifname $WAN accept                # office may go to the internet
    }
}

table ip nat {
    chain postrouting {
        type nat hook postrouting priority srcnat;
        oifname $WAN masquerade                         # hide the office behind the WAN address
    }
}
EOF
sudo nft -c -f /etc/nftables.conf && echo "syntax OK"
sudo systemctl enable --now nftables
sudo nft list ruleset
```

`nft -c` checks the file without loading it: always run it first. Read the rules out loud: the office may go **out** to the internet, replies come back, and **nothing else** passes. The office can't reach your management network or your host.

### Step 5: DHCP and DNS with dnsmasq

```bash
sudo apt install -y dnsmasq
```

The installer may report that dnsmasq failed to start: Ubuntu's own resolver already uses port 53 on the loopback address. The configuration below makes dnsmasq listen only on the office network, which fixes it.

```bash
sudo tee /etc/dnsmasq.d/office.conf > /dev/null <<'EOF'
# Listen only on the office network
interface=enp0s9
except-interface=lo
bind-interfaces

# DNS
domain-needed                # don't forward names without a dot
bogus-priv                   # don't forward reverse lookups for private ranges
domain=office.home.arpa
local=/office.home.arpa/     # answer for the office domain locally

# DHCP
dhcp-range=10.10.10.100,10.10.10.199,255.255.255.0,12h
dhcp-option=option:router,10.10.10.1
dhcp-option=option:dns-server,10.10.10.1
dhcp-authoritative
log-dhcp
EOF
sudo dnsmasq --test
sudo systemctl restart dnsmasq
systemctl status dnsmasq --no-pager
```

### Step 6: Bring the office client online

Start `lab-ofc-01` and log in at its window. It got its Netplan configuration from the template, with DHCP on its first adapter.

```bash
sudo hostnamectl set-hostname lab-ofc-01
ip -br a                          # 10.10.10.1xx/24 on enp0s3
ip route                          # default via 10.10.10.1
resolvectl status enp0s3          # DNS server 10.10.10.1
ping -c 3 10.10.10.1              # the router
ping -c 3 ubuntu.com              # the internet, through the router
sudo apt update                   # updates work
```

On the router, see what happened:

```bash
cat /var/lib/misc/dnsmasq.leases                 # the lease: MAC, IP, host name
journalctl -u dnsmasq --since "10 min ago"       # DHCPDISCOVER, OFFER, REQUEST, ACK
nslookup lab-ofc-01.office.home.arpa 10.10.10.1  # dnsmasq knows the client by name
```

Restart `lab-ofc-01` once so dnsmasq learns its new host name, then try the `nslookup` again.

### Step 7: Manage the office from your host

The office client isn't reachable from the host directly, and that's correct. Admins use the router as a **jump host**:

```bash
ssh -J youruser@192.168.56.30 youruser@10.10.10.1xx
```

Make it permanent in `~/.ssh/config` on the host:

```
Host lab-rtr-01
    HostName 192.168.56.30
    User youruser

Host lab-ofc-01
    HostName 10.10.10.1xx
    User youruser
    ProxyJump lab-rtr-01
```

Now `ssh lab-ofc-01` works. The connection to the client starts **from** the router, so the forward rules don't need to allow it.

### Step 8: Watch the traffic

On the router, in one terminal:

```bash
sudo tcpdump -ni enp0s9 icmp        # the office side: source 10.10.10.1xx
```

In a second terminal on the router:

```bash
sudo tcpdump -ni enp0s3 icmp        # the WAN side: source 10.0.2.15, the NAT in action
```

On the client, `ping -c 3 ubuntu.com`. The same packets appear on both sides with **different source addresses**. That's NAT, seen with your own eyes.

### Step 9: Check the firewall from both sides

A firewall you haven't tested is a firewall you hope works. Check it with nmap ([T9](../Toolkit/T9%20nmap%20-%20What%20Is%20Listening%20on%20Your%20Network.md)).

From your **host** (the management side):

```bash
sudo nmap -Pn 192.168.56.30           # expect: 22/tcp open, everything else filtered
```

From **`lab-ofc-01`** (the office side), after `sudo apt install -y nmap`:

```bash
sudo nmap -Pn 10.10.10.1              # expect: 53/tcp open (DNS), 22/tcp filtered
sudo nmap -sU -p 53,67 10.10.10.1     # DNS and DHCP over UDP
sudo nmap -sn 192.168.56.0/24         # the management network: only the router itself (.30) answers ping
```

Compare each result with your `nftables.conf`. Every open port must match a rule you wrote on purpose.

---

## Check that it works

- [ ] `lab-ofc-01` gets an address from `10.10.10.100–199`, gateway `10.10.10.1`, DNS `10.10.10.1`.
- [ ] From `lab-ofc-01`: `apt update` works, `ping 192.168.56.1` (your host) **fails**.
- [ ] `lab-rtr-01` survives a reboot with everything working (routing, NAT, DHCP, DNS).
- [ ] `ssh lab-ofc-01` from the host works through the jump host.
- [ ] You have the `tcpdump` output showing the address change, and a diagram of the network in your lab docs.
- [ ] nmap from the host shows only SSH open on `192.168.56.30`, and from the office client nothing on the management network answers except the router itself.

## Break it on purpose

Ask someone to break one thing on the router while you look away, or break it yourself and fix it the next day. Then, from the **client**, troubleshoot with the "no internet" ladder from 0N1.

1. `sudo sysctl -w net.ipv4.ip_forward=0`. Ping the router: works. Ping the internet: fails. Where do the packets stop? (`tcpdump` on both sides.)
2. Comment out the `masquerade` line, `sudo nft -f /etc/nftables.conf`. Packets leave the WAN with the source `10.10.10.1xx`. Why does no reply ever come back?
3. `sudo systemctl stop dnsmasq`, then renew the client's address: `sudo networkctl renew enp0s3`, or reboot the client. What address does it get now? (Answer: none, or a link-local `169.254.x.x` one, depending on the system.)
4. In `office.conf`, change the DNS option to `10.10.10.53` (no such server) and restart dnsmasq, then renew the client. `ping 10.10.10.1` works, `ping ubuntu.com` doesn't. Which rung of the ladder?

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| `sudo nft list ruleset -a` | Rules with their handles, so you can delete one: `sudo nft delete rule inet filter forward handle 7` |
| `counter` in a rule (`iifname $LAN oifname $WAN counter accept`) | `nft list ruleset` then shows how many packets matched: is the rule used at all? |
| `log prefix "DROP-FWD " ` before the policy | Dropped packets show up in `journalctl -k`: find out what's being blocked |
| `dhcp-host=08:00:27:xx:xx:xx,lab-ofc-srv,10.10.10.10` in dnsmasq | A **reservation**: the same address for one machine, every time |
| `address=/intranet.office.home.arpa/10.10.10.10` | A DNS name for an "office intranet" server |
| A Windows client | Attach `lab-win-01`'s adapter to `office-lan` temporarily (take a snapshot first): `ipconfig /all` shows the DHCP server, lease and DNS suffix from your router |

### Fun facts

- **The first routers were called IMPs.** The Interface Message Processors of the ARPANET in 1969 were refrigerator-sized computers whose only job was moving packets between networks: what `lab-rtr-01` does with 512 MB of memory.
- **Most home routers run Linux.** Under the hood, a typical home or small-office router runs a Linux kernel doing what you just configured: forwarding, NAT with netfilter, and very often dnsmasq for DHCP and DNS.
- **NAT was meant as a temporary fix.** It became common in the 1990s to save IPv4 addresses until IPv6 arrived. Thirty years later, almost every home and office still uses it.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "Explain NAT." | "Many private addresses share one public address. The router rewrites the source address of outgoing packets and remembers the connection, so replies can be sent back to the right inside host. I built it in my lab with nftables, and watched it with `tcpdump`: the same ping left the office side as 10.10.10.x and the WAN side as the router's address." |
| "A user has an IP but no internet. Walk me through it." | "Gateway first, then DNS, then beyond: ping the gateway, ping an external IP, then resolve a name. In my lab router I broke each one on purpose: no forwarding, no masquerade, a wrong DNS server. Each one shows a different symptom, and `tcpdump` on the router tells me exactly where the packets stop." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| The client gets no address | dnsmasq isn't running or listens on the wrong interface (`sudo ss -ulpn \| grep :67`); the input chain doesn't allow UDP 67; the client isn't on `office-lan` (check the adapter's name, it's case-sensitive) |
| dnsmasq: `failed to create listening socket for port 53: Address already in use` | It's trying to listen on all interfaces. Check `bind-interfaces` and `interface=enp0s9` in the file, and that no other file in `/etc/dnsmasq.d/` overrides it |
| The client pings the router but not the internet | `ip_forward` is 0, the forward rule or masquerade is missing, or the router itself has no internet (`ping` from the router) |
| Names don't resolve, IPs work | DNS option wrong, dnsmasq not answering on `10.10.10.1` (`nslookup ubuntu.com 10.10.10.1` on the router) |
| You locked yourself out of SSH on the router | A rule mistake in the input chain. Log in at the VM window and fix `/etc/nftables.conf`. That's why the management interface rule is the first thing to check |
| Interface names are different from `enp0s3/8/9` | Use the names `ip -br link` shows, in Netplan, `nftables.conf` and `office.conf` |
| After a reboot the router's network is back to DHCP | cloud-init rewrote Netplan. Add the file from Step 2 |

## Official documentation

- VirtualBox manual: [Internal networking](https://www.virtualbox.org/manual/topics/networkingdetails.html#network_internal) · [Host-only networking](https://www.virtualbox.org/manual/topics/networkingdetails.html#network_hostonly) · [NAT](https://www.virtualbox.org/manual/topics/networkingdetails.html#network_nat) · [`VBoxManage modifyvm`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-modifyvm)
- Ubuntu: [Networking how-to guides](https://documentation.ubuntu.com/server/how-to/networking/) · [Netplan documentation](https://netplan.readthedocs.io/en/stable/) · [`nft(8)`](https://manpages.ubuntu.com/manpages/noble/en/man8/nft.8.html) · [`dnsmasq(8)`](https://manpages.ubuntu.com/manpages/noble/en/man8/dnsmasq.8.html) · [`sysctl(8)`](https://manpages.ubuntu.com/manpages/noble/en/man8/sysctl.8.html) · [`tcpdump(8)`](https://manpages.ubuntu.com/manpages/noble/en/man8/tcpdump.8.html) · [`ssh(1)` (`-J`)](https://manpages.ubuntu.com/manpages/noble/en/man1/ssh.1.html)
- [The nftables wiki](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page)
- [RFC 1918: private addresses](https://www.rfc-editor.org/rfc/rfc1918) · [RFC 8375: `home.arpa`](https://www.rfc-editor.org/rfc/rfc8375)
