# 0S1 · Staying Safe: Passwords, 2FA, Updates, Phishing, Malware

> 🚧 **Work in progress.** This lesson is a draft under review. Content, commands and tasks may still change.

| | |
|---|---|
| **Level** | 0 · Trainee |
| **Tracks** | Security (main) · Identity & Access |
| **Target audience** | Beginners who will soon be responsible for other people's computers and accounts, starting with their own |
| **Prerequisites** | [0C1](0C1%20Virtualize%20Everything.md) (KeePassXC lab database), [0L1](0L1%20Linux%20Basics.md) (key-only SSH, `apt`), [0W1](0W1%20Windows%20Basics.md) (`labuser` and `labadmin`, firewall profiles). [0A1](0A1%20Your%20First%20Script%20and%20Your%20First%20Backup.md) is recommended |
| **Time** | 6–8 hours (theory 2–3 h, practice 4–5 h) |
| **You will need** | Your phone, with an authenticator app (Microsoft Authenticator, Google Authenticator or any TOTP app). Optional: a FIDO2 security key |

## Lesson objective

Learn the everyday security habits every admin must have, and must teach users: strong passwords in a manager, two-factor authentication, prompt updates, spotting phishing, and knowing what antivirus and firewalls do. Then apply them to your own accounts and to every machine in your lab.

By the end of this lesson you can:

- explain what makes a password strong, and why length beats complexity;
- use a password manager properly, and generate passphrases;
- explain the kinds of two-factor authentication, which are stronger, and set it up with recovery codes;
- keep Linux and Windows machines updated, and explain why updates are the most important security control;
- recognise phishing by its signs, and know what to do when someone clicks;
- check Microsoft Defender and a Linux firewall, and explain what they do and don't protect against.

### What you will have at the end

| Result | Used in |
|---|---|
| **2FA** on your most important personal accounts (email, password manager, GitHub), with recovery codes stored safely | Your own safety; GitHub for your lab repository |
| A **lab password database** checked for weak and reused passwords, with generated passphrases | Every lesson from now on |
| **All lab VMs updated**, with automatic security updates checked on Ubuntu, and an update log | 1L2, 1M1, every Junior lesson |
| **`ufw` firewall** on `lab-ubu-01` that allows only SSH | 1L2, 1N1 |
| **Microsoft Defender** checked on `lab-win-01`, with a detection you triggered and found in the history | 1S1, monitoring lessons |
| A one-page **phishing checklist** for users | 0O1 (helpdesk), your future colleagues |
| A `0S1-done` snapshot of all VMs | A safe point to return to |

## Before you start

### You should already be able to

- Open your KeePassXC lab database from 0C1, and add an entry.
- SSH to `lab-ubu-01`, and RDP to `lab-win-01` with `labuser`.
- Update Ubuntu with `apt` (0L1), and open Windows Settings and `wf.msc` (0W1).

### Quick self-check

- [ ] I know where my KeePassXC lab database is, and its master password.
- [ ] My phone has an authenticator app installed, or I'm ready to install one.
- [ ] All VMs have a recent snapshot.

## Your lab for this lesson

```
 You (personal accounts: email, password manager, GitHub)  ── 2FA, recovery codes
   │
 Host ── KeePassXC lab database ── health check, passphrases
   │
   │ Host-only network 192.168.56.0/24
   ├── lab-ubu-01  192.168.56.10   updates, unattended-upgrades, ufw firewall
   ├── lab-ubd-01  192.168.56.11   updates
   └── lab-win-01  192.168.56.20   Windows Update, winget, Defender, firewall review
```

> **This lesson touches your real accounts.** Everything you do to them is something you choose and confirm yourself. Before turning on 2FA anywhere, save the **recovery codes**: they're the only way back in if you lose your phone.

---

## Theory

Everything you need for this lesson is in this file. **Theory** explains how attacks usually happen and which habits stop them. The **[Step-by-step guide](#step-by-step-guide)** shows how to apply each habit on your accounts and lab machines, and the **Practice** tasks follow it. Official documentation is linked in every section.

### How most attacks really start

Movies show hackers breaking through firewalls with clever code. Real incidents usually start much more simply:

| How attackers get in | What stops it | Section |
|---|---|---|
| **Stolen or guessed passwords**, often reused from another site that was breached | Unique passwords in a manager, and **2FA** | [Passwords](#passwords), [2FA](#two-factor-authentication) |
| **Phishing**: a user types their password into a fake page, or opens a malicious attachment | Training, a checklist, 2FA, email filtering | [Phishing](#phishing-and-social-engineering) |
| **Known vulnerabilities** in software that wasn't updated | **Updates**, as soon as possible | [Updates](#updates) |
| **Exposed services**: RDP or a database open to the internet | Firewalls, VPNs, turning off what isn't needed | [Firewalls](#firewalls-on-each-machine) |
| **Users with too many rights**, so one infection takes over everything | Standard accounts, least privilege (0W1) | — |

Notice that most of these are about **people and habits**, not technology. That's why this is a Trainee lesson: you'll apply these habits every day, and teach them to users.

### Passwords

**Official documentation:** [NIST SP 800-63B: Digital Identity Guidelines, authentication](https://pages.nist.gov/800-63-4/sp800-63b.html) · [KeePassXC user guide](https://keepassxc.org/docs/KeePassXC_UserGuide)

Attackers don't guess passwords one by one at a login page. They take databases of **leaked passwords** from breached websites and try them against other sites (*credential stuffing*), or they crack stolen password hashes offline, billions of guesses per second. Against that:

| What matters | Why |
|---|---|
| **Length** | Each extra character multiplies the work. 16+ characters is a good target |
| **Unique for every site** | Then a breach at one site doesn't open the others. This is the most important rule |
| **Not predictable** | `Summer2026!` meets every "complexity rule" and is in every cracking list |
| **Not in known breach lists** | Many password managers can check this for you |

What modern guidelines (such as NIST's) **no longer** recommend: forced changes every 90 days (people just add `1`, `2`, `3`), and complex composition rules ("one uppercase, one symbol…"), which create predictable passwords. Change a password when there's a reason: a breach, a suspicion, a person leaving.

**Passphrases** are long and easy to remember: four to six random words, like `cactus-orbit-velvet-tuesday-lamp`. The words must be **chosen randomly** (by a generator or dice), not a quote or song line.

**Password managers** make unique passwords practical. You remember **one** strong master password; the manager generates and stores the rest:

| Type | Examples | Good for |
|---|---|---|
| Local, file-based | **KeePassXC** (0C1) | Full control, works offline. You handle syncing and backups of the file |
| Cloud-based | Bitwarden, 1Password, Proton Pass | Sync across devices, sharing in families and teams |
| Built into the browser or OS | Edge, Chrome, Firefox, Apple Passwords | Easy start; usually enough for personal use |
| Company vaults | Privileged access management systems | Admin passwords, shared service accounts (Level 2) |

> **Admins never ask users for their passwords**, and never send passwords in the same email as the user name. Use a password manager's secure sharing, or tell the second half by phone.

### Two-factor authentication

**Official documentation:** [GitHub: configuring 2FA](https://docs.github.com/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication) · [Microsoft account: two-step verification](https://support.microsoft.com/account-billing/how-to-use-two-step-verification-with-your-microsoft-account-c7910146-672f-01e9-50a0-93b4585e7eb4) · [FIDO Alliance: passkeys](https://fidoalliance.org/passkeys/)

A **factor** is a type of proof:

- something you **know**: a password, a PIN;
- something you **have**: a phone, a security key;
- something you **are**: a fingerprint, your face.

**Two-factor** (2FA) or **multi-factor authentication** (MFA) needs two **different types**. A stolen password alone is then useless. Two passwords are still one factor.

Not all second factors are equally strong:

| Method | How it works | Strength |
|---|---|---|
| **SMS or voice code** | A code sent to your phone number | Weakest: codes can be intercepted, and attackers can move your number to their SIM (*SIM swapping*). Still far better than nothing |
| **Email code** | A code sent to your email | Only as safe as the email account |
| **Authenticator app (TOTP)** | The app shows a 6-digit code that changes every 30 seconds, calculated from a secret shared once via a QR code | Good. Works offline. Can still be phished: a fake page can ask for the code too |
| **Push notification** | "Is this you signing in?" → Approve | Good **with number matching** (type the number shown on the screen). Without it, attackers send dozens of prompts until a tired user taps Approve (*MFA fatigue*) |
| **Security key or passkey (FIDO2)** | A USB/NFC key, or a passkey in your phone or computer, proves itself only to the **real** website | Strongest: **phishing-resistant**, because a fake site gets nothing it can use |

**Recovery codes** are one-time codes for when you lose your second factor. Save them when you enable 2FA, store them in your password manager **and** on paper in a safe place. Without them, losing your phone can mean losing the account.

**Which accounts first?** Your **email** (it can reset every other password), your **password manager**, then accounts with money, work, and code (GitHub).

### Updates

**Official documentation:** [Ubuntu Server: automatic updates](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/) · [Ubuntu security notices](https://ubuntu.com/security/notices) · [Windows Update overview](https://learn.microsoft.com/windows/deployment/update/windows-update-overview)

When a vendor fixes a security hole, the fix also tells attackers where the hole was. Within days, sometimes hours, they attack machines that haven't installed it. **Most successful attacks use vulnerabilities for which a fix already existed.**

| What to update | How | How often |
|---|---|---|
| **Windows** | Windows Update; in companies, managed by WSUS or Intune (Level 1–2) | Monthly security updates on **Patch Tuesday**, the second Tuesday |
| **Ubuntu** | `apt`; **unattended-upgrades** installs security updates automatically, and is on by default | Daily checks |
| **Applications** | Their own updaters, Microsoft Store, `winget upgrade --all`, `apt` | Browsers and PDF readers: as soon as possible, they face the internet all day |
| **Firmware** | BIOS/UEFI, router, NAS, printers | Often forgotten. Check a few times a year |
| **Phones** | Settings → Software update | As soon as available |

Updates often need a **restart** to take effect. A server that "installed" a fix but hasn't restarted is still vulnerable. On Ubuntu, the file `/var/run/reboot-required` appears when that's the case; Windows shows it in Settings → Windows Update.

> **Updates also break things sometimes.** That's why companies test them on a few machines first, then roll them out in waves. The answer is careful updating, never "no updates". And it's another reason to have snapshots and backups.

**CVE** numbers (for example CVE-2024-3094) identify publicly known vulnerabilities. Vendors' security notices list which CVEs each update fixes. You'll see them in tickets and news.

### Phishing and social engineering

**Official documentation:** [Microsoft: protect yourself from phishing](https://support.microsoft.com/windows/protect-yourself-from-phishing-0c7ea947-ba98-3bd9-7184-430e1f860a44) · [Microsoft Defender SmartScreen](https://learn.microsoft.com/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)

**Social engineering** attacks the person instead of the computer: tricking someone into giving a password, clicking a link, opening a file, or sending money. **Phishing** is social engineering by email; the same tricks come by SMS (*smishing*), phone (*vishing*), chat, and QR codes (*quishing*).

The warning signs:

| Sign | Example |
|---|---|
| **Urgency or fear** | "Your account will be closed in 24 hours", "Unusual sign-in detected" |
| **A request out of the ordinary** | The CEO, by email, asks you to buy gift cards or change a supplier's bank account |
| **The sender address doesn't match** | Display name "IT Support", address `it-support@helpdesk-portal-secure.com` |
| **The link goes somewhere else** | Hover over it (or long-press on a phone): the real address appears. Read the domain **from the right**: in `northbank.com.secure-login.net`, the real domain is `secure-login.net` |
| **Look-alike domains** | `rnicrosoft.com` (r+n looks like m), `paypa1.com`, extra words like `-support`, `-verify` |
| **Unexpected attachments** | Invoices you didn't expect, `.zip`, `.html`, `.iso` files, Office files that ask you to "Enable content" |
| **Asking for credentials or codes** | No real service asks for your password or 2FA code by email or phone. Ever |
| **Too good to be true** | Prizes, refunds, a parcel waiting for a small customs fee |

Modern phishing is often well written and personalised, with no spelling mistakes. Check the **signs above**, not the grammar.

**When in doubt:** don't click; go to the site by typing its address yourself, or call the person on a number you already know. Report the message to IT (most mail apps have a *Report phishing* button).

**When someone already clicked**, the helpdesk playbook:

1. **Don't blame.** People who fear blame hide incidents, and hidden incidents grow. Thank them for reporting quickly.
2. Did they **type a password**? Change it immediately, from a different, clean device, and end all sessions. Check whether 2FA settings or mail forwarding rules were changed.
3. Did they **open a file** or run something? Disconnect the computer from the network (unplug or turn off Wi-Fi), don't turn it off, and escalate to security.
4. **Write down** what happened, when, and what was clicked, and keep the email for analysis.

### Malware and antivirus

**Official documentation:** [Microsoft Defender Antivirus in Windows](https://learn.microsoft.com/defender-endpoint/microsoft-defender-antivirus-windows) · [Tamper protection](https://learn.microsoft.com/defender-endpoint/prevent-changes-to-security-settings-with-tamper-protection) · [Windows Security app](https://support.microsoft.com/windows/stay-protected-with-the-windows-security-app-2ae0363d-0ada-c064-8b56-6a39afb6a963)

| Type | Does |
|---|---|
| **Virus / worm** | Spreads by itself, through files or the network |
| **Trojan** | Pretends to be something useful |
| **Ransomware** | Encrypts files and demands payment. Often also steals data first and threatens to publish it |
| **Infostealer** | Steals saved passwords, browser cookies and session tokens. A stolen session can bypass 2FA |
| **Remote access tool** | Gives an attacker control of the computer |

**Microsoft Defender Antivirus** is built into Windows and is good enough for most uses. What it does:

| Feature | What it means |
|---|---|
| **Real-time protection** | Scans files as they're opened, downloaded or run |
| **Cloud-delivered protection** | Asks Microsoft's cloud about new, unknown files, to catch new threats in seconds |
| **Tamper protection** | Stops malware (and users) from turning Defender off |
| **SmartScreen** | Warns about known malicious websites and unknown downloaded programs |
| **Controlled folder access** | Ransomware protection: only trusted apps may change protected folders (off by default) |
| **Protection history** | What was found, when, and what was done |

Antivirus is **one layer**, not a guarantee: new malware may not be recognised yet, and phishing a password needs no malware at all. That's why updates, least privilege, 2FA and backups matter just as much.

**Linux** desktops and servers usually don't run classic antivirus. They rely on updates, packages only from trusted repositories, least privilege, and firewalls. File servers that store Windows files sometimes run **ClamAV** to scan them. Companies use **EDR** (endpoint detection and response) on all systems, covered in the Security track later.

### Firewalls on each machine

**Official documentation:** [Ubuntu Server: firewalls](https://documentation.ubuntu.com/server/how-to/security/firewalls/)

A **host firewall** decides which network connections a machine accepts. The default rule for servers: **block everything incoming, then allow only what the machine is for.**

| System | Firewall | Default |
|---|---|---|
| Windows | Windows Defender Firewall, with Domain/Private/Public profiles (0W1) | **On**, blocks unrequested incoming connections |
| Ubuntu | `ufw` (Uncomplicated Firewall), a friendly front end to the kernel's firewall | Installed, but **off** |
| Your home | The router's NAT and firewall ([0N1](0N1%20How%20Networks%20Work.md#public-and-private-addresses-and-nat)) | Blocks unrequested incoming connections |

`lab-ubu-01` is a server that's only managed over SSH, so the rule is simple: deny incoming, allow SSH.

### Your own devices, and physical security

A few habits that cost nothing:

- **Lock the screen** every time you leave the desk: `Win+L`, `Ctrl+Cmd+Q` on macOS, `Super+L` on Ubuntu.
- **Encrypt disks** of laptops and phones: BitLocker or Device Encryption on Windows, FileVault on macOS, the encryption option during Ubuntu installation. A stolen laptop then reveals nothing.
- **Don't plug in found USB sticks.** Attackers leave them in car parks on purpose.
- **Don't let people follow you through a door** that needs a badge (*tailgating*). It feels rude to stop them; it's your job.
- **Use the guest Wi-Fi** for visitors and smart gadgets ([0N1](0N1%20How%20Networks%20Work.md#your-home-network-and-wi-fi)).

---

## Step-by-step guide

### Checking and improving your password database

In **KeePassXC**:

1. **Database → Reports → Health Check**: lists weak, reused and expired passwords, with a score for each.
2. **Database → Reports → HIBP** (Have I Been Pwned): checks passwords against known breaches. The online check sends only the first characters of each password's hash, never the password itself. Use it on your lab database; decide yourself whether you want it on your personal one.
3. For each weak entry: open it → the **dice icon** next to the password → **Passphrase** tab → 5–6 words → **Apply**. Then change the password on the real system too.
4. **Tools → Password Generator** works without an entry, for anything else.

Change the lab passwords on the machines themselves:

```bash
passwd                              # your own password on Ubuntu (asks for the old one)
sudo passwd otheruser               # another user's password
```

On Windows (as admin): `net user labuser *`, or **Ctrl+Alt+Del → Change a password** for your own.

> **Don't store 2FA codes (TOTP) in the same database as the passwords** for important accounts. KeePassXC can do it, but then one stolen file holds both factors. Keep the authenticator on your phone.

### Turning on 2FA, safely

The steps differ per service, but the pattern is always the same:

1. Sign in, go to **Security** (or *Password and security*, *Sign-in options*).
2. Choose **Authenticator app** (or a security key / passkey, if you have one).
3. Scan the **QR code** with the app on your phone. The app now shows a 6-digit code for this account.
4. Type the current code to confirm.
5. **Save the recovery codes**: copy them into the account's entry in your password manager, and print or write them down and keep them somewhere safe at home.
6. **Sign out and in again** to test it, before you close the settings page.
7. If the service offers **passkeys**, add one too. It's both easier and safer than a code.

Never scan a 2FA QR code someone sends you, and never read a code to anyone who calls you.

### Updating Ubuntu

```bash
sudo apt update                       # refresh the package lists
apt list --upgradable                 # what would change
sudo apt upgrade                      # install updates
sudo apt autoremove                   # remove packages nothing needs any more
ls /var/run/reboot-required 2>/dev/null && cat /var/run/reboot-required.pkgs   # restart needed? because of what?
sudo reboot                           # if it is
```

**Automatic security updates** (unattended-upgrades) are on by default on Ubuntu. Check them:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades          # both lines should end in "1"
systemctl status unattended-upgrades --no-pager  # the service is active
sudo unattended-upgrade --dry-run --debug 2>&1 | tail -20    # what it would install now
less /var/log/unattended-upgrades/unattended-upgrades.log     # what it installed before
```

If `20auto-upgrades` is missing: `sudo dpkg-reconfigure -plow unattended-upgrades` and answer **Yes**.

By default it installs **security** updates only, and **doesn't** restart the machine. Restarts stay your decision (or a scheduled maintenance window).

### Updating Windows and its apps

1. **Settings → Windows Update → Check for updates**. Install everything, restart, and check again until nothing is left.
2. **Settings → Windows Update → Update history**: what was installed and when. Note the KB numbers.
3. **Settings → Windows Update → Advanced options**: turn on **Receive updates for other Microsoft products**.
4. **Apps**, in Terminal (Admin):

```powershell
winget upgrade                  # what can be updated
winget upgrade --all            # update everything winget knows
```

5. **Microsoft Store → Library → Get updates** for Store apps.

### Checking Microsoft Defender

**Windows Security** (`Win`, type *Windows Security*):

| Page | Check |
|---|---|
| **Virus & threat protection** | No warnings. *Manage settings*: Real-time protection, Cloud-delivered protection and **Tamper Protection** all **On** |
| **Virus & threat protection → Protection history** | What was found and what happened to it |
| **Virus & threat protection → Quick scan** | Runs a scan of the usual hiding places |
| **Firewall & network protection** | Which profile is active, all firewalls on |
| **App & browser control** | SmartScreen settings on |
| **Device security** | Core isolation, TPM, Secure Boot |

The same in PowerShell:

```powershell
Get-MpComputerStatus | Select-Object AMServiceEnabled, RealTimeProtectionEnabled, IsTamperProtected, AntivirusSignatureLastUpdated
Start-MpScan -ScanType QuickScan
Get-MpThreatDetection           # detections, with time and file
```

Reference: [`Get-MpComputerStatus`](https://learn.microsoft.com/powershell/module/defender/get-mpcomputerstatus).

**Testing it safely: the EICAR file.** The antivirus industry agreed on a harmless test file: a short line of text that every antivirus treats as a virus, so you can test detection without real malware. It's published by EICAR, the European Institute for Computer Antivirus Research, on its [test file page](https://www.eicar.org/download-anti-malware-testfile/). Do this **only on `lab-win-01`**, never on a work computer, where it will alert the security team.

### Turning on `ufw` without locking yourself out

On `lab-ubu-01`, **keep a second SSH session open** while you do this. If something goes wrong, you can fix it from there, or from the VirtualBox console.

```bash
sudo ufw status verbose                 # inactive by default
sudo ufw default deny incoming          # block everything coming in…
sudo ufw default allow outgoing         # …allow everything going out
sudo ufw allow OpenSSH                  # BEFORE enabling: allow SSH (port 22)
sudo ufw show added                     # check the rules waiting to be applied
sudo ufw enable                         # answer y
sudo ufw status numbered                # check
```

Now open a **new** SSH session from your host. If it works, you're safe. Then:

```bash
sudo ufw limit OpenSSH                  # also slow down password-guessing: max 6 connections in 30 seconds per IP
sudo ufw delete 1                       # remove a rule by its number (status numbered)
sudo ufw logging on                     # blocked connections are logged in /var/log/ufw.log
```

> **The golden rule of remote firewalls:** allow your way in **before** you turn on "deny", and test with a **new** connection while the old one is still open. Admins who skip this end up driving to the data centre.

---

## Practice

> Take snapshots of all VMs before you start. Tasks 1 and 2 involve your personal accounts: go slowly and save recovery codes before anything else.

### Task 1: Your password database

1. Run **Health Check** on your KeePassXC **lab** database ([guide](#checking-and-improving-your-password-database)). How many weak or reused passwords does it find?
2. Replace every weak lab password with a generated **passphrase** (5+ words): your Ubuntu user on each Linux VM, `labuser` and `labadmin` on Windows. Change each on the machine first, then save it in the database, then test the login.
3. For your **personal** passwords (in whatever manager you use): how many sites share the same password? Make a list of the five most important accounts, and plan to give each a unique password. Start with your email.
4. Check that your KeePassXC database file is **backed up** somewhere other than your host's disk (0A1). A password database without a backup is a single point of failure.

### Task 2: Two-factor authentication

1. Turn on 2FA with an **authenticator app** for your personal **email** account, following the [safe pattern](#turning-on-2fa-safely). Save the recovery codes **before** you finish.
2. Do the same for your **password manager** (if it's a cloud service) and **GitHub** (create an account if you don't have one: you'll need it for your lab repository in 0X).
3. For each account, write in your notes: which 2FA method, where the recovery codes are, and whether a passkey or security key is possible.
4. Find the list of **devices and sessions** signed in to your email account. Do you recognise all of them? Sign out the ones you don't.

### Task 3: Update everything

1. On `lab-ubu-01` and `lab-ubd-01`: update with `apt`, check whether a restart is needed and **why** (`reboot-required.pkgs`), restart if so ([guide](#updating-ubuntu)).
2. On `lab-ubu-01`: check that unattended-upgrades is active, see what it would install, and find the last thing it installed in its log.
3. On `lab-win-01`: Windows Update until nothing is left, then `winget upgrade --all` ([guide](#updating-windows-and-its-apps)). Note the KB numbers of the latest updates.
4. Your **host**, your **phone**, and your **router**: are they up to date? (For the router, just check the firmware version on its admin page; update only if you know how to recover it.)
5. Start an **update log** in your lab notes: date, machine, what was updated, restart yes/no, any problems. You'll keep it for the rest of the course.

### Task 4: Firewall on the server

1. On `lab-ubu-01`, turn on `ufw` exactly as in the [guide](#turning-on-ufw-without-locking-yourself-out), with a second SSH session open.
2. Test from your host: SSH still works. Then test a port that isn't allowed: install a small web server for a moment (`python3 -m http.server 8000`) and try `curl http://192.168.56.10:8000` from your host. It fails. Allow it (`sudo ufw allow 8000/tcp`), test again, then remove the rule and stop the web server.
3. Turn on logging and find your blocked attempt in `/var/log/ufw.log`.
4. On `lab-win-01`, run `Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction`. Compare the Windows defaults with what you just set on Ubuntu.

### Task 5: Microsoft Defender

1. On `lab-win-01`, go through each page of **Windows Security** ([guide](#checking-microsoft-defender)). Are all protections on? Is Tamper Protection on?
2. Run `Get-MpComputerStatus` and a quick scan from PowerShell. When were the signatures last updated?
3. Trigger a detection with the **EICAR test file** on `lab-win-01` only, following EICAR's instructions. What did Defender do? Find it in **Protection history** and with `Get-MpThreatDetection`.
4. As `labuser` (a standard user), try to turn off real-time protection. What happens? Why is that a good thing?

### Task 6: Spot the phish

Here are three fictional messages. For each, list **every** warning sign you see, and say what the right action is.

**Message A**
> **From:** NorthBank Security &lt;alerts@northbank-secure-verify.com&gt;
> **Subject:** ⚠️ Unusual sign-in blocked: action required within 24 hours
>
> We detected a sign-in attempt from an unknown device. To avoid suspension of your account, confirm your identity now: **[Verify my account](#task-6-spot-the-phish)**
> (the link points to `https://northbank.com.account-check.info/login`)

**Message B**
> **From:** Maria Lopez, CEO &lt;maria.lopez.ceo@gmail.com&gt;
> **Subject:** Quick favour
>
> Hi, are you at your desk? I'm in a meeting and can't talk. I need you to buy four 100 € gift cards for a client today. Send me the codes by email. I'll explain later. Please keep this between us.

**Message C**
> **From:** ParcelGo &lt;noreply@parcelgo-delivery.net&gt;
> **Subject:** Your parcel could not be delivered
>
> A customs fee of 1.99 € is due. Open the attached form to reschedule delivery: `Delivery_Form_2026.html`

Then, in your **own** mailbox, find a real spam or phishing message (look in the spam folder) and **show its original headers** (in most web mail: ⋯ → *Show original* or *View message source*). Find the real sender address and the **Return-Path**. Don't click anything in it.

### Task 7: The phishing checklist

1. Write `~/lab/docs/phishing-checklist.md` (or a document on your host): one page that a non-technical colleague could follow. Include:
   - the warning signs, in plain words;
   - "what to do if you're not sure";
   - "what to do if you already clicked", in numbered steps;
   - who to contact (for your lab: you).
2. Ask a friend or family member to read it. Could they follow it? Fix what confused them.
3. Take a `0S1-done` snapshot of all VMs.

### Done when

- [ ] Your lab database has no weak or reused passwords, and every lab account uses a generated passphrase that you've tested
- [ ] Your personal email, password manager and GitHub have 2FA with an app (or a security key or passkey), and their recovery codes are stored safely in two places
- [ ] All VMs are fully updated and restarted, unattended-upgrades is confirmed on `lab-ubu-01`, and your update log has its first entries
- [ ] `ufw` on `lab-ubu-01` denies incoming connections except SSH, and you tested both an allowed and a blocked port
- [ ] Defender on `lab-win-01` is fully on, and you found your EICAR detection in Protection history
- [ ] You found every warning sign in the three sample messages
- [ ] Your phishing checklist is written and has been read by someone non-technical
- [ ] All VMs have a `0S1-done` snapshot

---

## Q&A: check yourself

1. How do attackers usually get passwords? Why is reusing a password so dangerous?
2. Which is stronger, `P@ssw0rd2026!` or `cactus-orbit-velvet-tuesday-lamp`? Why?
3. Why do modern guidelines no longer recommend forced password changes every 90 days?
4. What's a password manager, and what's the one password you still have to remember?
5. Name the three types of authentication factor. Are a password and a security question two factors?
6. Rank these from weakest to strongest: authenticator app, SMS code, security key, push with number matching.
7. What is MFA fatigue, and what stops it?
8. Why are passkeys and security keys called "phishing-resistant"?
9. What are recovery codes for, and where should you keep them?
10. Why is installing updates quickly so important? What's Patch Tuesday?
11. What does unattended-upgrades do by default, and what doesn't it do?
12. A server installed a kernel update yesterday. Is it protected?
13. Name five warning signs of a phishing email.
14. In `https://login.microsoftonline.com.verify-user.net/auth`, what's the real domain?
15. A user tells you they typed their password into a strange page an hour ago. What do you do, in order?
16. What does Tamper Protection do in Microsoft Defender?
17. Why is antivirus not enough on its own?
18. You enable `ufw` on a remote server over SSH. What must you do **before** `ufw enable`?
19. What is the EICAR test file, and why do you only use it in your lab?

## Discussion question

Users in a small company complain: "2FA is annoying, the password rules are annoying, the updates restart my computer at the worst moment. Security just gets in the way of work." How would you answer them? What could IT do to make security **easier** for users without making it weaker?

---

## Extra tasks for self-study

- **A security key or passkey.** If you have a FIDO2 key (or a phone that supports passkeys), add it to your GitHub and email accounts. Then sign in with it. How is it different from typing a code?
- **BitLocker in the lab.** `lab-win-01` has a virtual TPM (VirtualBox adds one for Windows 11). Turn on BitLocker for `C:` (**Settings → Privacy & security → Device encryption**, or **Control Panel → BitLocker Drive Encryption** on Pro/Enterprise), and save the **recovery key** in your lab database. Where else do companies store recovery keys? Reference: [BitLocker overview](https://learn.microsoft.com/windows/security/operating-system-security/data-protection/bitlocker/).
- **Check your firewall from the outside.** Follow [T9 · nmap](../Toolkit/T9%20nmap%20-%20What%20Is%20Listening%20on%20Your%20Network.md): scan `lab-ubu-01` from your host with `ufw` off and on, and compare. Which ports change from *closed* to *filtered*? Then compare with `sudo ss -tulpn` inside the VM.
- **SSH logins, revisited.** On `lab-ubu-01`, count failed SSH logins in `auth.log` (0L2). Then look at `ufw limit`: how would it slow down a password-guessing attack? Why doesn't that matter much for your server? (Hint: 0L1.)
- **Read a security notice.** Open the [Ubuntu security notices](https://ubuntu.com/security/notices) and pick a recent one for a package you have installed (`apt list --installed | grep <name>`). Which CVEs does it fix? Is your version patched?
- **Mail forwarding rules.** Attackers who get into a mailbox often add a rule that forwards everything to them. Find where forwarding rules are in your email settings, and check there are none you don't know.
- **Windows: lock screen policy.** On `lab-win-01`, set the screen to lock automatically after 5 minutes of inactivity (**Settings → Accounts → Sign-in options → Dynamic lock / If you've been away**; or the screen saver settings with *On resume, display logon screen*).

---

## Tips and Tricks (TaT)

### Keyboard shortcuts that save time

| Shortcut | What it does |
|---|---|
| `Win+L` / `Super+L` / `Ctrl+Cmd+Q` | Lock the screen on Windows / Ubuntu / macOS. Make it a reflex |
| `Ctrl+Shift+U` / `Ctrl+B` in KeePassXC | Open the entry's URL / copy its user name |
| `Ctrl+C` in KeePassXC (on an entry) | Copy the password; KeePassXC clears the clipboard after 10 seconds |
| `Ctrl+Shift+V` in KeePassXC | Auto-Type: types user name and password into the window you came from |
| Long-press a link on a phone | Shows the real address without opening it |

### Useful tricks

| Trick | What it does |
|---|---|
| Hover over a link and read the bottom-left of the browser | The real destination, before you click |
| Read a domain from the right | `anything.realbank.com` belongs to `realbank.com`; `realbank.com.anything.net` belongs to `anything.net` |
| `openssl rand -base64 24` | A random 32-character password from the Linux terminal |
| `sudo ufw status numbered` → `sudo ufw delete N` | Remove exactly the rule you mean |
| `apt list --upgradable 2>/dev/null \| grep -i security` | Which pending updates are security updates |
| `Get-HotFix \| Sort-Object InstalledOn -Descending \| Select-Object -First 5` | The latest Windows updates installed |
| A note in the password manager entry | Where the recovery codes are, when 2FA was set up, which phone |
| A different e-mail alias for each kind of service | Easier to spot phishing: a "bank" email to your shopping alias is fake |

### Fun facts

- **The first computer password was "hacked" in 1962.** At MIT, users of the CTSS time-sharing system had passwords to limit their computer time. A researcher, Allan Scherr, printed the password file to get more hours. Passwords have been leaking ever since.
- **The man behind the "complex password" rules regretted them.** Bill Burr wrote the 2003 NIST guidance that led to rules like "one capital, one number, one symbol, change every 90 days". In 2017 he said publicly that he regretted much of it. NIST's newer guidelines dropped those rules.
- **"Phishing" is spelled with "ph"** after *phreaking*, the 1970s hobby of hacking the phone network. The word appeared in the mid-1990s, when attackers posed as AOL staff to steal account passwords.
- **Patch Tuesday has existed since 2003.** Microsoft moved to a fixed monthly day so admins could plan. The Wednesday after is jokingly called "Exploit Wednesday".
- **The most famous social engineer** made a career of it: Kevin Mitnick said he got most of his access by simply calling people and asking, not by hacking computers. Later he became a security consultant.
- **The first internet worm** (the Morris worm, 1988) used weak passwords among its methods, with a built-in list of a few hundred common ones. Many of the same passwords still appear in every year's lists of leaked passwords.

### Just for fun

- **Roll a passphrase.** Get five dice and a printed word list from a diceware generator built into your password manager, or just use KeePassXC's passphrase generator and watch the "entropy" number grow as you add words. How many words until it says *Excellent*?
- **ROT13, the "encryption" of the early internet.** `echo "Uryyb, nqzva!" | tr 'A-Za-z' 'N-ZA-Mn-za-m'`. Run the result through the same command again. Why is this not real encryption?
- **How long to crack?** Count the possible passwords: 8 lowercase letters = 26⁸ ≈ 209 billion. A modern graphics card can try billions of fast hashes per second. How many seconds? Now try 5 random words from a list of 7,776: 7,776⁵ ≈ 2.8 × 10¹⁹. `python3 -c "print(26**8, 7776**5)"`.
- **Phish your family (kindly).** Show them the three sample messages from Task 6 and see who spots all the signs. Give a prize.

### Tip: say it in an interview

Interviewers love candidates with a home lab, but only if they can talk about it. Use your lab as experience: say clearly that it's **your lab**, never pretend it was a production system, and talk about what went wrong and how you fixed it. Problems you solved are worth more than steps you followed.

Use this structure for every answer: **what the task was → what you did → what you learned or would do differently**. Below are typical questions for this lesson, with example answers. Rewrite them in your own words, with your own details: what really happened in *your* lab.

| They ask | You can say |
|---|---|
| "A user thinks they clicked a phishing link. What do you do?" | "Thank them for reporting it, then find out whether they typed a password or opened a file. If a password: change it from a clean device, end all sessions, check 2FA settings and mail forwarding rules. If a file: disconnect the computer from the network, leave it on, and escalate. And write everything down. I've written a phishing checklist for users along these lines." |
| "What makes a good password policy?" | "Length over complexity, unique passwords in a password manager, checks against breached passwords, no forced 90-day changes, and MFA everywhere, ideally phishing-resistant. That follows current NIST guidance. In my lab, every account uses a generated passphrase from KeePassXC." |
| "Which kind of MFA would you recommend?" | "Phishing-resistant methods like passkeys or FIDO2 keys where possible, an authenticator app with number matching otherwise, and SMS only as a last resort. And always recovery codes, stored safely." |
| "How do you keep servers patched?" | "Automatic security updates where it's safe, like unattended-upgrades on Ubuntu, monthly Patch Tuesday updates for Windows, a check for pending restarts, and a log of what was updated when. In my lab I check `/var/run/reboot-required` and keep an update log." |
| "How do you secure a new Linux server?" | "Key-only SSH, no root login, updates with unattended-upgrades, and a firewall that denies everything except what the server is for. On my lab server, ufw allows only SSH. I always allow SSH and test with a second session before enabling the firewall, so I can't lock myself out." |
| "Is antivirus enough?" | "No, it's one layer. Phishing a password needs no malware, and new malware isn't always recognised. You also need updates, least privilege, MFA, and backups. In my lab I checked that Defender's tamper protection stops even a standard user from turning it off." |

> **Show, don't just tell.** Put your phishing checklist and your update log in your lab repository (no passwords, no personal account details). A short, clear checklist for users shows you think about people, not just machines.

---

## Troubleshooting

### Passwords and 2FA

| Problem | Likely cause and fix |
|---|---|
| The authenticator code is always "wrong" | The phone's clock is wrong. TOTP codes depend on the time: set the phone to automatic time |
| Lost the phone with the authenticator app | Use a **recovery code**. If you have none, follow the service's account recovery, which can take days. This is why recovery codes come first |
| New phone: codes didn't move with it | Most authenticator apps need their own backup or transfer turned on. Move each account before wiping the old phone, or use recovery codes and set 2FA up again |
| Changed a lab password, now can't log in | Keyboard layout (`y`/`z`, symbols) or a typo while changing it. Use the VirtualBox console, or restore the snapshot. Test new passwords before closing the old session |
| KeePassXC HIBP report says "unavailable" | The online check is blocked, or you need to download the offline file. Skip it for the lab database; Health Check works offline |

### Updates

| Problem | Likely cause and fix |
|---|---|
| `Could not get lock /var/lib/dpkg/lock-frontend` | unattended-upgrades or another `apt` is running. Wait a few minutes (`ps aux \| grep -i apt`). Never delete the lock file |
| `The following packages have been kept back` | Updates that need new dependencies, or phased updates rolling out gradually. Usually fine to wait; `sudo apt install <package>` installs one on purpose |
| Windows Update stuck at a percentage | Give it time (an hour in a VM isn't unusual), check free disk space, restart and try again. **Settings → System → Troubleshoot → Other troubleshooters → Windows Update** |
| Windows Update fails with an error code | Search the code in Microsoft's documentation. Common fixes: free disk space, restart, run the troubleshooter |
| An update broke something | Restore the snapshot in the lab. At work: uninstall the update, report it, and wait for a fixed version. Never stop updating altogether |

### Firewall and Defender

| Problem | Likely cause and fix |
|---|---|
| Locked out of `lab-ubu-01` after `ufw enable` | Log in on the VirtualBox console, then `sudo ufw allow OpenSSH` or `sudo ufw disable` |
| SSH through the NAT port forward (port 2222 from 0C1) stopped | The forwarded connection still arrives on port 22, so `ufw allow OpenSSH` covers it. If you restricted SSH to `192.168.56.0/24`, forwarded connections come from the NAT network and are blocked |
| `ufw status` says inactive after a restart | You didn't run `ufw enable`, only added rules. Enable it |
| Defender says "Your virus & threat protection is managed by your organization" | A policy is set (on work computers that's normal). On the lab VM, check you didn't change Group Policy |
| You can't turn off real-time protection as admin | Tamper Protection is on, as it should be. Turn Tamper Protection off first, only if you really have to, and turn both back on |
| The EICAR file isn't detected | Real-time protection is off, or the file was saved with extra characters. Check the instructions on EICAR's page, and `Get-MpComputerStatus` |

---

## Answer key (for mentors)

1. Mostly from data breaches of other sites, phishing and malware (infostealers), not by guessing at login pages. A reused password leaked from one site opens every other site where it's used (credential stuffing).
2. The passphrase: it's much longer and built from random words, while `P@ssw0rd2026!` is a dictionary word with predictable substitutions and a year, which cracking tools try first.
3. Forced changes lead to predictable patterns (`Password1`, `Password2`) and written-down passwords, without real security gain. Change on evidence of compromise instead.
4. A program that generates, stores and fills in unique passwords, encrypted. You remember its master password (and protect the account with 2FA).
5. Something you know, have, are. No: a password and a security question are both "know", so it's still one factor.
6. SMS code → authenticator app → push with number matching → security key (FIDO2/passkey).
7. Attackers with a stolen password trigger many push prompts until the user approves one to make them stop. Number matching (typing the number shown on the sign-in screen), limits on prompts, and phishing-resistant methods stop it.
8. The key or passkey checks the website's real domain cryptographically and only answers the genuine site. A fake site gets nothing it can use, even if the user is fooled.
9. Signing in when the second factor is lost. Keep them in the password manager and on paper in a safe place at home, not only on the phone.
10. Fixes reveal the vulnerability, and attackers exploit unpatched systems quickly. Patch Tuesday is Microsoft's monthly security update day, the second Tuesday of the month.
11. It automatically installs security updates daily. It doesn't restart the machine (by default), so kernel and some library updates need a planned reboot.
12. Not fully until it restarts: the old kernel is still running. Check `/var/run/reboot-required`.
13. Any five of: urgency or threats; unusual requests (gift cards, bank changes); mismatched sender address; links pointing elsewhere; look-alike domains; unexpected attachments; requests for passwords or codes; too good to be true.
14. `verify-user.net`.
15. Thank them; change the password immediately from a clean device; sign out all sessions; check MFA settings, forwarding rules and recent account activity; check whether the same password was used elsewhere and change those too; record what happened and escalate to security according to procedure.
16. It prevents changes to key security settings (real-time protection, cloud protection and others) by malware and by local users, including admins, unless it's turned off first through the proper channel.
17. Not all threats involve malware (phishing a password), new malware may not be recognised yet, and malware can sometimes disable or evade it. It's one layer among updates, least privilege, MFA, backups and monitoring.
18. Allow SSH (`ufw allow OpenSSH`) and keep a second session open, then test with a new connection.
19. A harmless, standard text file that all antivirus products detect as if it were malware, for testing. On work machines it triggers real security alerts and investigations.

**Discussion:** acknowledge the frustration, explain the why briefly with real examples, then reduce friction: single sign-on so there are fewer passwords; passkeys or Windows Hello instead of passwords and codes; "remember this device" and risk-based MFA so prompts appear only when something is unusual; a password manager for everyone; updates scheduled outside working hours with restart deadlines users can choose; short, friendly training instead of long lectures; an easy "report phishing" button with a thank-you. Good security design makes the safe way the easy way.
