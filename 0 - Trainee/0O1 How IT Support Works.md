# 0O1 · How IT Support Works: Tickets, Users, Documentation

> 🚧 **Work in progress.** This lesson is a draft under review. Content, commands and tasks may still change.

| | |
|---|---|
| **Level** | 0 · Trainee |
| **Tracks** | Operations & Leadership (main) |
| **Target audience** | Beginners heading for a first job in IT support, helpdesk or as a junior admin |
| **Prerequisites** | The earlier Level 0 lessons, because you'll write tickets about problems you met in them. A GitHub account with 2FA ([0S1](0S1%20Staying%20Safe.md)) |
| **Time** | 6–8 hours (theory 2 h, practice 4–6 h) |
| **You will need** | A friend or family member for 20 minutes (a role-play call). No new VMs |

## Lesson objective

Learn how IT support is organised and how to work inside it: take a problem from a user, turn it into a clear ticket, solve or escalate it, and document it so the next person doesn't start from zero.

By the end of this lesson you can:

- explain how a helpdesk is organised: tiers, escalation, SLAs and the life of a ticket;
- tell an incident from a service request, a problem and a change, and set a priority from impact and urgency;
- ask a user the right questions and keep them informed;
- write a ticket another admin can act on without calling you;
- troubleshoot with a fixed method, and write down what you did;
- write a knowledge-base article and a lab README in Markdown;
- ask for help in a way that gets you fast, useful answers.

### What you will have at the end

| Result | Used in |
|---|---|
| A **private GitHub repository** `homelab`, set up as your ticket system with labels for type and priority | Every lesson from now on: each problem becomes an issue |
| **Three complete tickets** for real problems from your lab, from report to resolution | Interviews: real examples of your troubleshooting |
| A **KB article**: a how-to another person can follow | Your lab documentation |
| A **lab README**: overview, diagram, inventory, naming scheme, access, backups, change log | The 0X capstone, your portfolio |
| A one-page **support playbook**: questions to ask, ticket template, priority matrix, escalation rules | Your first support job |

## Before you start

### You should already be able to

- Everything from the earlier Level 0 lessons. You'll write tickets about real problems you met there, so look through your lab notes now.
- Sign in to GitHub with 2FA.

You **don't** need Git on the command line for this lesson. Everything is done in the GitHub website. Git itself comes in Level 1.

### Quick self-check

- [ ] I can sign in to GitHub, and 2FA is on.
- [ ] I have lab notes, a network diagram (0N1), an update log (0S1) and a backup plan (0A1).
- [ ] I can remember at least three problems I had to solve in my lab.

## Your lab for this lesson

```
 You, the helpdesk ──── GitHub: private repository "homelab"
                         ├── Issues      = your ticket system (labels: type, priority, status)
                         ├── README.md   = your lab documentation
                         └── docs/       = KB articles, playbook, backup plan, checklists
 The "users" ────────── a friend (role-play call), and your own lab problems
 The systems ────────── lab-ubu-01, lab-ubd-01, lab-win-01 (no changes needed)
```

> **Keep the repository private** for now. In the 0X capstone you'll review it, remove anything sensitive, and decide whether to make it public as your portfolio. **Never** put passwords, keys, your home's public IP or personal details in it, private or not.

---

## Theory

Everything you need for this lesson is in this file. **Theory** explains how support teams work and the words they use. The **[Step-by-step guide](#step-by-step-guide)** gives templates: a ticket, a call checklist, a KB article and a README. The **Practice** tasks use them on your lab.

### What IT support does

IT support keeps people working. Users don't care about servers or networks: they care that they can sign in, print, open files and join meetings. Support is where IT meets people, and how it handles them decides what the whole company thinks of IT.

| Name | Usually means |
|---|---|
| **Helpdesk** | The first point of contact: answers calls, emails, chats; fixes common problems |
| **Service desk** | A helpdesk plus requests, changes and communication: a single point of contact for all of IT |
| **Desktop support / field support** | Hands-on work on devices: laptops, printers, meeting rooms |
| **System administration** | Servers, networks, identity, backups: Tier 2–3 |
| **MSP** (managed service provider) | A company that provides IT support to other companies. A common first job |

### Tiers and escalation

Most support teams work in **tiers**. Each handles what it can, and passes the rest up:

| Tier | Who | Handles | Example |
|---|---|---|---|
| **Tier 0** | The user, with self-service | Password reset portal, knowledge base, FAQ | "How do I connect to the VPN?" answered by a KB article |
| **Tier 1** | Helpdesk | Common, documented problems; logs every contact; gathers information | Account unlock, Outlook profile, printer queue, "how do I…" |
| **Tier 2** | Experienced admins | Deeper troubleshooting, server and network checks, things not in the KB | A shared drive is slow for one department |
| **Tier 3** | Specialists, engineers | Design-level problems, bugs, complex systems | A database cluster fails over unexpectedly |
| **Vendor** | The manufacturer's support | Faults in their product | A firewall bug, a hardware warranty replacement |

**Escalation** means passing a ticket on:

- **functional** escalation: to someone with more **knowledge** (Tier 1 → Tier 2);
- **hierarchical** escalation: to someone with more **authority**, when a decision, money or a priority change is needed (to a team lead or manager).

Escalating isn't failing. Escalating **late** is. And escalating **without information** is the most common reason Tier 2 sends a ticket back. A good escalation says what you know, what you've tried, and what you think it might be.

### Types of tickets

These terms come from **ITIL**, a widely used framework of IT service management practices. You don't need to study ITIL now, but every company uses these words:

| Type | What it is | Example | Goal |
|---|---|---|---|
| **Incident** | Something that worked has stopped working, or got worse | "I can't print", "the website is down" | Restore service **fast**, even with a workaround |
| **Service request** | A normal request for something standard | New user account, software installation, access to a folder | Fulfil it as agreed |
| **Problem** | The **unknown cause** behind one or more incidents | "Printing fails every Monday morning for everyone" | Find the root cause and fix it permanently |
| **Change** | A planned modification to a system | Installing updates on a server, a new firewall rule | Make it safely: plan, approve, test, roll back if needed |

Incident and problem are often confused. An **incident** is fixed when the user can work again; a **problem** is fixed when it can't happen again. Restarting the print spooler fixes the incident; finding the driver that crashes it every Monday fixes the problem.

### Priority: impact × urgency

Not everything is urgent, even when the user says so. Priority comes from two questions:

- **Impact:** how many people or how much of the business is affected?
- **Urgency:** how fast does it get worse, and is there a workaround?

|  | **Urgency: high** (no workaround, getting worse) | **Urgency: medium** | **Urgency: low** (workaround exists, can wait) |
|---|---|---|---|
| **Impact: high** (many users, a whole site, a key service) | **P1** Critical | **P2** High | **P3** Medium |
| **Impact: medium** (a team, a department) | **P2** High | **P3** Medium | **P4** Low |
| **Impact: low** (one user) | **P3** Medium | **P4** Low | **P4** Low |

Typical examples: email down for the whole company = **P1**. One user can't print but can use the printer next door = **P4**. The CEO can't join a board meeting in 10 minutes = one user, but high urgency and high business impact: many companies treat VIPs as a special case, and that's a policy decision, not yours to invent.

### SLAs and the life of a ticket

An **SLA** (service level agreement) promises how fast IT reacts. Two clocks are common:

| Clock | Means | Example for P1 / P4 |
|---|---|---|
| **Response time** | Time until someone starts working on it and tells the user | 15 minutes / 1 working day |
| **Resolution time** | Time until service is restored | 4 hours / 5 working days |

A ticket moves through **states**:

```
New ──▶ Assigned ──▶ In progress ──▶ Resolved ──▶ Closed
                         │    ▲          │
                         ▼    │          └── user says "still broken" ──▶ reopened
                  Waiting for user / vendor
                  (the SLA clock often pauses here)
```

**Resolved** means you believe it's fixed; **Closed** means the user confirmed, or didn't answer within an agreed time. Always **confirm with the user** before you resolve: "fixed" is their word, not yours.

### Talking to users

The technical fix is often the easy part. What users remember is how they were treated.

| Do | Don't |
|---|---|
| Let them explain first, then ask questions | Interrupt with a solution after five words |
| Repeat the problem back in your words: "So since this morning, Outlook asks for your password and won't accept it?" | Assume you know what they mean |
| Use plain language: "the connection to the server" | "Your Kerberos ticket expired so the TGS request failed" |
| Say what you'll do and when you'll get back: "I'll check the server and call you before 2 p.m." | Disappear for two days |
| Admit what you don't know: "I'm not sure yet, I'll find out" | Guess and present it as fact |
| Stay calm with angry users: the anger is about the problem, not about you | Argue, or blame the user, the vendor or a colleague |
| Ask **permission** before you take control of their screen, and tell them what you're doing | Open their files or emails "while you're there" |
| **Verify the identity** of anyone asking for a password reset or access, the way your procedure says | Reset a password because the caller sounds stressed and claims to be a manager (0S1: social engineering) |

**Questions that find the problem fast:**

| Question | Why |
|---|---|
| What exactly were you trying to do? | The goal, not just the symptom |
| What happened instead? What does the error say, **word for word**? Can you send a screenshot? | Error messages are searchable; "it doesn't work" isn't |
| When did it start? Did it ever work? | New setup vs something that broke |
| **What changed?** New device, update, password change, moved desk? | Most problems follow a change |
| Is it just you, or colleagues too? | One user = their device or account; everyone = a server or the network |
| Does it happen every time, or sometimes? | Reproducible problems are much easier |
| What have you already tried? | Saves repeating it, and sometimes explains new symptoms |
| How is it affecting your work? Is there a deadline? | Impact and urgency, for the priority |

### A troubleshooting method

Experienced admins seem to "just know". In reality they follow a method, often without noticing. This one is widely taught (CompTIA uses a similar version):

1. **Identify the problem.** Gather information, ask the questions above, reproduce it if you can. Note what changed.
2. **Form a theory** of the likely cause. Start with the simple and obvious: is it plugged in, signed in, updated, out of disk space?
3. **Test the theory.** If it's confirmed, go on. If not, form a new theory, or escalate.
4. **Plan the fix**, and think about its side effects. Does it need a change approval or a maintenance window?
5. **Fix it, and verify** that the whole system works, not just the symptom. Ask the user to confirm.
6. **Document** the cause, the fix, and what you learned. Update the KB if it might happen again.

The network ladder from [0N1](0N1%20How%20Networks%20Work.md#troubleshooting-no-internet-the-ladder) is the same method, applied to networks.

### Documentation

If it isn't written down, it didn't happen, and it will have to be rediscovered by someone else at 3 a.m.

| Document | For | Example |
|---|---|---|
| **Ticket notes** | The history of one case. **Work notes** (internal) and **user-visible comments** are usually separate | "Checked DNS on the user's laptop: points to 192.0.2.53, should be DHCP. Fixed." |
| **KB article** | A repeatable solution, for colleagues or users | "How to map the shared drive" |
| **Runbook / procedure** | Exact steps for a routine or emergency task | "Monthly patching of the file server", "Restore from backup" |
| **System documentation** | What exists and how it's built | Network diagram, server list, the lab README |
| **Change log** | What was changed, when, by whom, why | "2026-12-07: enabled ufw on lab-ubu-01 (SSH only), see #12" |

Good documentation is **short, current and findable**. A one-page README that's right beats a fifty-page document from 2019.

**Markdown** is the plain-text format of this course, GitHub, many wikis and ticket systems: `#` for headings, `-` for lists, `**bold**`, `` `code` ``, tables with `|`. Reference: [GitHub: basic writing and formatting syntax](https://docs.github.com/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

### Asking for help well

Everyone gets stuck. The skill is getting unstuck fast without wasting other people's time.

1. **Try first, but set a time limit.** Read the error, check the docs, search. If you've made no progress in 30 minutes on something urgent (or a couple of hours on something that can wait), ask.
2. **Describe the goal, not just your attempt.** People sometimes ask how to do their (strange) solution instead of describing the real problem: "How do I disable the firewall?" when the real question is "why can't the app connect?". This is called the **XY problem**.
3. **Give the context in one message:** what you're trying to do, the environment, the exact error, what you've tried and what happened.
4. **Make it easy to answer:** short, formatted, with the error as text (not a photo of the screen).
5. **Close the loop:** say what fixed it, and write it down so you don't ask twice.

A good help request:

> **Goal:** Back up `~/lab` from `lab-ubu-01` to `lab-ubd-01` with a script.
> **Problem:** The script stops at the `rsync` step with `Permission denied (publickey)`.
> **Environment:** Ubuntu 24.04 on both, dedicated key `~/.ssh/backup_ed25519`, `backup-target` alias in `~/.ssh/config`.
> **Tried:** `ssh backup-target hostname` also fails. `ssh -i ~/.ssh/backup_ed25519 user@192.168.56.11 hostname` works.
> **Question:** Why does the alias fail when the key works directly?

(Can you see the answer already? Writing a good question often solves it: that's called **rubber duck debugging**.)

---

## Step-by-step guide

### Setting up GitHub Issues as your ticket system

**Official documentation:** [Creating a repository](https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-new-repository) · [About issues](https://docs.github.com/issues/tracking-your-work-with-issues/about-issues) · [Managing labels](https://docs.github.com/issues/using-labels-and-milestones-to-track-work/managing-labels) · [Issue templates](https://docs.github.com/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository)

1. On GitHub: **+** (top right) → **New repository**. Name: `homelab`. Visibility: **Private**. Tick **Add a README file**. **Create repository**.
2. **Issues → Labels**. Delete the default labels you don't need, and create these:

   | Label | Colour (suggestion) | Meaning |
   |---|---|---|
   | `type: incident` | red | Something broke |
   | `type: request` | blue | Something new is needed |
   | `type: problem` | purple | Root cause of repeated incidents |
   | `type: change` | yellow | A planned change |
   | `P1` … `P4` | dark red → grey | Priority from the [matrix](#priority-impact--urgency) |
   | `waiting` | white | Waiting for user, vendor or something else |
   | `machine: lab-ubu-01`, `machine: lab-win-01`, … | green | Which system |

3. **Settings → General → Features → Issues → Set up templates** → **Bug report** → edit it into the [ticket template](#a-ticket-template) below, and rename it *Incident*. **Propose changes** → **Commit changes**. Now every new issue offers your template.
4. Issues open and close like tickets. Use **comments** as ticket notes, **labels** for type, priority and state, and **Close as completed** (resolved) or **Close as not planned** (won't fix, duplicate).

Companies use dedicated tools (ServiceNow, Jira Service Management, Freshservice, Zendesk, or open-source GLPI and osTicket), but the ideas are exactly the same: fields, states, priority, notes, links between tickets.

### A ticket template

```markdown
## Summary
<!-- One sentence: who, what, since when. -->

## Impact and urgency
- Who is affected: <!-- one user / a team / everyone -->
- Workaround: <!-- yes, which / no -->
- Priority: <!-- P1–P4, from the matrix -->

## Environment
<!-- Machine, OS and version, network, account. -->

## Steps to reproduce
1.
2.

## Expected result

## Actual result
<!-- Exact error text, copied, not retyped. Screenshot if useful. -->

## What has been tried

## What changed recently
```

**Writing the title.** A good title lets someone understand the ticket from the list alone: **[what] [symptom] [where/who] [since when]**.

| Bad | Good |
|---|---|
| Help!!! | `labuser` can't connect to lab-win-01 over RDP since Dec 7 |
| Network problem | lab-ubd-01: no internet, names don't resolve, IPs work |
| Script doesn't work | backup-lab.sh fails at rsync step: Permission denied (publickey) |
| Printer | Finance printer 2nd floor prints blank pages for all users since 9:00 |

### Working a ticket

As you work, add **comments** in this rhythm:

1. **Acknowledge** (first response): "Received, I'm looking at it. Next update by 14:00." Set the labels.
2. **Work notes**, short and factual, with times: what you checked, the result, what you think it means.

   > 10:12 `ping 192.168.56.20` from host: timeout.
   > 10:15 `Test-NetConnection 192.168.56.20 -Port 3389`: True. So the VM is up and RDP listens; ping is blocked by the firewall. Not the cause.
   > 10:20 Error in mstsc: "To sign in remotely, you need the right to sign in through Remote Desktop Services". `net localgroup "Remote Desktop Users"` → `labuser` not a member.

3. **Resolution**: the cause, the fix, how you verified it, and anything for the future.

   > **Cause:** `labuser` was not in *Remote Desktop Users* (removed during the 0S1 password change… by me).
   > **Fix:** added it back with `net localgroup "Remote Desktop Users" labuser /add`.
   > **Verified:** RDP as `labuser` works from the host; user confirmed.
   > **Follow-up:** added "check group membership" to the RDP KB article.

4. **Close** after confirmation. Link related tickets (`#3`) and the KB article.

### The call checklist

Keep this next to you when you take a call or chat:

1. Greet, give your name, and **get theirs**, their contact details and their device name.
2. **Verify identity** if they ask for a password reset or access.
3. Let them explain. Then **repeat it back** in your words.
4. Ask the [questions that find the problem](#talking-to-users): exact error, since when, what changed, just them or others, what they tried, impact and deadline.
5. **Open the ticket while you talk**, not afterwards from memory.
6. Fix it now if it's quick and documented; otherwise set expectations: what happens next and when they'll hear from you.
7. Before ending: "Is there anything else?" Give them the ticket number.

For remote help on Windows, **Quick Assist** is built in: the user gives you a code, sees what you see, and can stop the session at any time. Reference: [Quick Assist](https://learn.microsoft.com/windows/client-management/client-tools/quick-assist).

### A KB article template

```markdown
# How to <do the thing>

**Applies to:** <systems, versions>   **Last checked:** <date>   **Owner:** <you>

## When to use this
<!-- The situation or the symptom, in the user's words. -->

## Before you start
<!-- What you need: rights, tools, information. -->

## Steps
1. <!-- One action per step. Exact names of buttons and commands. -->
2.

## Check that it worked

## If it didn't work
<!-- The common mistakes, and who to contact. -->
```

### The lab README

A README is the front door of your repository. GitHub shows it on the repository's main page. Reference: [About READMEs](https://docs.github.com/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes).

```markdown
# Home lab

My lab for learning system administration: Linux and Windows VMs on VirtualBox.
Last updated: 2026-12-07

## Overview
<!-- 2–3 sentences: what it is, what it's for. -->

## Network diagram
<!-- Image or text diagram from 0N1. No public IP. -->

## Inventory
| Name | OS | Role | Host-only IP | Access |
|---|---|---|---|---|
| lab-ubu-01 | Ubuntu Server 24.04 | Server | 192.168.56.10 | SSH (keys only) |
| lab-ubd-01 | Ubuntu Desktop 24.04 | Workstation, backup target | 192.168.56.11 | SSH, console |
| lab-win-01 | Windows 11 Enterprise (eval) | Workstation | 192.168.56.20 | RDP (NLA) |

## Naming scheme
<!-- lab-<os>-<number>, e.g. lab-ubu-01. -->

## Access
<!-- How to connect. Where credentials are kept (e.g. "KeePassXC lab database"), never the credentials themselves. -->

## Backups
<!-- What, where, how often, how to restore. Link to docs/backup-plan.md. -->

## Security baseline
<!-- Key-only SSH, ufw, updates, Defender… -->

## Documentation
- [KB: …](docs/…)
- [Phishing checklist](docs/phishing-checklist.md)

## Change log
| Date | Change | Ticket |
|---|---|---|
| 2026-12-07 | Enabled ufw on lab-ubu-01, SSH only | #4 |
```

GitHub can draw diagrams from text (Mermaid). Reference: [Creating diagrams](https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams). A plain text diagram in a code block works everywhere.

---

## Practice

### Task 1: Your ticket system

1. Create the private `homelab` repository, labels and the incident template, following the [guide](#setting-up-github-issues-as-your-ticket-system).
2. Check the repository is **private**: **Settings → General → Danger Zone** shows *Change visibility: Make public*, which means it's private now.
3. Open a test issue with the template to see it works, then close it as *not planned*.

### Task 2: Three real tickets

Look through your lab notes for three real problems you solved in earlier lessons. For example:

- SSH refused your key, or you locked yourself out (0L1);
- `ping` to `lab-win-01` failed, or `labuser` couldn't use RDP (0W1);
- a VM lost internet after a network change (0N1);
- the backup script failed (0A1);
- `ufw` or an update caused trouble (0S1).

For **each** one, write a complete ticket as if it were happening now:

1. A good **title** ([formula](#a-ticket-template)) and the **template** filled in completely, with the **exact** error text.
2. **Labels**: type, priority (justify it with the [matrix](#priority-impact--urgency) in one sentence), machine.
3. **Work notes** as comments, with times, following the [troubleshooting method](#a-troubleshooting-method): each theory, test and result, including the wrong theories.
4. A **resolution** comment: cause, fix, how you verified it, follow-up.
5. **Close** it.

Then read the three tickets as if you were a colleague who has never seen your lab. Could you understand and repeat the fix without asking anything? Improve what's unclear.

### Task 3: Triage practice

For each message, decide: **type** (incident, request, problem, change), **impact**, **urgency**, **priority**, and **who** should handle it (Tier 1, Tier 2, vendor, manager). Write one line of reasoning for each.

1. "Hi, I need Adobe Acrobat installed on my laptop, no rush."
2. "NOBODY in the office can get on the internet!!!"
3. "My mouse is really slow, I've restarted twice."
4. "The finance system crashes every time we run the month-end report. This is the fourth time this month."
5. "Please create an account for the new colleague starting next Monday."
6. "I clicked a link in an email and typed my password, then the page went blank."
7. "We'd like to install the latest updates on the file server this weekend."
8. "The CEO's laptop won't turn on and she's presenting to investors in 20 minutes."

### Task 4: A role-play call

Ask a friend to play a user. Give them the **user card** below (don't read it yourself first, if you can avoid it). You're the helpdesk. Use the [call checklist](#the-call-checklist), and open a ticket in your repository **during** the call.

> **User card** (for your friend only)
> You're Sam from Sales. You call because "the shared drive is gone". The details, to give **only if asked**:
> - It's the `S:` drive. It was there yesterday.
> - This morning you got a new password because the old one expired. You changed it on your laptop.
> - You're working from home today, on the home Wi-Fi.
> - The VPN icon in the corner shows "disconnected". You didn't notice it.
> - Colleagues in the office can see the drive.
> - You need a price list from it for a customer call in one hour.
> Be a bit impatient. If they ask good questions, help them. If they use jargon, say you don't understand.

After the call:

1. Finish the ticket: what's the likely cause? (Think: what's different about Sam today?) What priority?
2. Ask your friend: Did you feel listened to? Was anything confusing? What would have made it better?
3. Write three things you'd do differently next time in your playbook (Task 7).

### Task 5: A KB article

Write one KB article in `docs/` in your repository, using the [template](#a-kb-article-template), for something another person might need to do in your lab. Ideas:

- *How to connect to lab-win-01 over Remote Desktop*;
- *How to restore files from the lab backup*;
- *What to do when a lab VM has no internet*.

Give it to someone else (or read it a week later) and follow it exactly as written. Fix every step where you had to guess.

### Task 6: Your lab README

1. Replace the default `README.md` with your lab README, following the [template](#the-lab-readme). Use your network diagram from 0N1 (without your public IP), your inventory, naming scheme, backup plan summary and security baseline.
2. Add your existing documents to `docs/` (in the browser: **Add file → Upload files**): backup plan, phishing checklist, cheat sheet, KB article. **Check each file for passwords, keys and personal details first.**
3. Start the **change log** with the real changes you made in Level 0, with dates if you know them, and link the tickets from Task 2.

### Task 7: Your support playbook

Write `docs/support-playbook.md`, one page:

- your call checklist (in your own words);
- your ticket template and title formula;
- the priority matrix;
- when you escalate, and what you include when you do;
- the three lessons from your role-play call;
- your "asking for help" template.

### Done when

- [ ] Your private `homelab` repository has labels, an incident template and no sensitive data
- [ ] Three closed tickets tell the full story of a real lab problem each: report, work notes, resolution
- [ ] All eight triage examples have a type, priority and owner, with reasoning
- [ ] You did a role-play call, opened the ticket during it, and found the likely cause
- [ ] A KB article was tested by following it exactly
- [ ] Your README describes your lab, with diagram, inventory, access (no secrets), backups and change log
- [ ] Your support playbook is in `docs/`

---

## Q&A: check yourself

1. What's the difference between Tier 1, Tier 2 and Tier 3 support?
2. What's the difference between functional and hierarchical escalation?
3. What should a good escalation include?
4. Incident, service request, problem, change: give an example of each.
5. When is an incident resolved, and when is a problem resolved?
6. How is priority calculated? Give a P1 and a P4 example.
7. What's the difference between response time and resolution time?
8. Why should you confirm with the user before resolving a ticket?
9. A user calls: "My computer doesn't work." Which questions do you ask first?
10. Why is "What changed?" one of the most useful questions?
11. Someone calls, says they're a manager, and asks for an urgent password reset. What do you do?
12. Name the six steps of the troubleshooting method.
13. What's the difference between work notes and user-visible comments?
14. What makes a ticket title good? Rewrite "Email broken".
15. What's a KB article for? What's a runbook for?
16. What's the XY problem? Give an example.
17. Why should error messages be copied as text, not described or photographed?
18. What must never go into a README or a ticket, even in a private repository?

## Discussion question

Your helpdesk has a rule: "Tier 1 must solve 80% of tickets without escalating." Your colleague now spends three hours on tickets they should have escalated after thirty minutes, so they don't spoil the number. What's wrong with the rule? How would you measure a helpdesk's performance in a way that doesn't create the wrong behaviour?

---

## Extra tasks for self-study

- **Problem management.** Look at your three tickets. Do any of them share a root cause (for example, "I change network settings without a snapshot")? Open a `type: problem` issue that links them, and describe a permanent fix.
- **A change ticket.** Before your next lab change (for example in 0X), open a `type: change` issue first: what, why, risk, how to test, how to roll back. Then do the change and close it with the result.
- **Quick Assist.** If you have two Windows machines (or the host and `lab-win-01` with internet access), try Quick Assist: one side gives help, the other gets it. What can the helper see and do? How does the user stop it?
- **Templates for requests.** Create a second issue template for `type: request`: who needs what, by when, approved by whom.
- **Read a real KB.** Pick a Microsoft Learn troubleshooting article for a Windows error you've met. How is it structured? What could your KB article borrow from it?
- **Metrics.** Over the next level, keep counting: how many tickets you opened, how long each took to resolve, and how many you had to reopen. What do the numbers tell you about your own work?

---

## Tips and Tricks (TaT)

### Keyboard shortcuts that save time

| Shortcut | Where | What it does |
|---|---|---|
| `Win+Shift+S` | Windows | Screenshot of an area, for tickets |
| `Shift+Cmd+4` | macOS | The same |
| `Print Screen` or `Shift+Print` | Ubuntu | Screenshot tool |
| `c` | GitHub Issues | Create a new issue |
| `l` / `a` | An open GitHub issue | Edit labels / assignees |
| `Ctrl+Enter` | GitHub comment box | Post the comment |
| `?` | GitHub | Shows all keyboard shortcuts |

### Useful tricks

| Trick | What it does |
|---|---|
| Copy error dialogs with `Ctrl+C` | Most Windows error boxes copy their full text, even without a visible button |
| `systeminfo \| clip` (Windows) | Copies system details straight to the clipboard, to paste into a ticket |
| `command 2>&1 \| tee ~/ticket-42.txt` (Linux) | Saves the full output, including errors, for the ticket |
| Write `#12` in a GitHub comment | Links issue 12 automatically |
| "Fixes #12" in a commit message (Level 1) | Closes issue 12 when the commit reaches the main branch |
| Saved replies (GitHub settings) | Stock answers like "Received, I'm on it" in two clicks |
| Times in work notes: `10:15` | Makes the timeline readable, and shows SLA compliance |
| End every call with "anything else?" | Prevents the second call ten minutes later |

### Fun facts

- **The first computer bug was a real insect.** In 1947, Grace Hopper's team found a moth stuck in a relay of the Harvard Mark II computer. They taped it into the logbook with the note "First actual case of bug being found". The word "bug" for faults was already older, but the moth is still in the Smithsonian.
- **Rubber duck debugging** comes from the book *The Pragmatic Programmer* (1999): a programmer carried a rubber duck and explained their code to it line by line. Saying the problem out loud often reveals the answer. Many helpdesks have a duck on a desk.
- **ITIL was born in a government office.** The UK government's computer agency wrote the first ITIL books in the late 1980s, because its departments all ran IT differently. It became the most widely used IT service management framework in the world.
- **"Have you tried turning it off and on again?"** became a famous TV catchphrase because it so often works: a restart clears memory, restarts stuck services and applies pending updates. Real helpdesks still ask it, just more politely, and they ask what happened before the restart, because restarting also wipes the evidence.
- **Most tickets are the same few problems.** Password resets and account lockouts are often one of the biggest categories in helpdesk statistics. That's why self-service password reset is one of the first things companies automate.

### Just for fun

- **Translate the jargon.** Take one of your ticket resolutions and rewrite it for a user who knows nothing about IT, in two sentences. Then for a manager, in one sentence, about impact and cost. Three audiences, three texts.
- **Ticket title golf.** Take the worst title you can imagine ("pls help urgent!!!") and improve it in as few words as possible while keeping it useful. Compare with a friend.
- **The duck.** Get a rubber duck (or any toy) for your desk. Next time you're stuck in the lab, explain the problem to it out loud, step by step. Count how often it "solves" the problem.
- **The users' view.** For one day, write down every small IT annoyance you meet yourself: a slow login, a confusing error, a password prompt. Which ones would a helpdesk ever hear about? Most people never call; they just suffer.

### Tip: say it in an interview

Interviewers love candidates with a home lab, but only if they can talk about it. Use your lab as experience: say clearly that it's **your lab**, never pretend it was a production system, and talk about what went wrong and how you fixed it. Problems you solved are worth more than steps you followed.

Use this structure for every answer: **what the task was → what you did → what you learned or would do differently**. Below are typical questions for this lesson, with example answers. Rewrite them in your own words, with your own details: what really happened in *your* lab.

| They ask | You can say |
|---|---|
| "Tell me about a difficult problem you solved." | Use one of your three tickets, and follow its work notes: what you saw, your first theory and why it was wrong, how you found the real cause, how you verified the fix. Mention that you documented it. If you can, show the ticket. |
| "How do you prioritise when you have many tickets?" | "By impact and urgency: how many people are affected and whether there's a workaround. An outage for everyone comes before one user's slow mouse, even if that user calls three times. And I keep everyone informed, so waiting users know when to expect an answer." |
| "When do you escalate?" | "When I've used up my knowledge or my time box, or when I need a decision I'm not allowed to make. And I escalate with everything I know: what I've checked, the results, and my best guess, so the next person doesn't start from zero." |
| "How do you handle an angry user?" | "Let them explain without interrupting, show I understand by repeating it back, focus on what I can do and when, and then do it. The anger is about the problem. In a role-play exercise I practised exactly this, and the feedback was that repeating the problem back made the biggest difference." |
| "How do you document your work?" | "Every problem in my lab becomes a ticket in a GitHub repository, with work notes and a resolution. I keep a README with a diagram, inventory and change log, and KB articles for repeatable tasks. I test each KB article by following it word for word." |
| "Someone calls asking for a password reset. What do you do?" | "First verify their identity according to the procedure, even if they're in a hurry or say they're a manager: that's a classic social engineering trick. Then reset it, force a change at next sign-in, and log it in the ticket." |

> **Show, don't just tell.** Your three tickets, KB article and README are exactly the kind of material interviewers rarely see from junior candidates. Prepare a cleaned-up version you can show on screen.

---

## Troubleshooting

### GitHub

| Problem | Likely cause and fix |
|---|---|
| No **Issues** tab in the repository | Issues are switched off: **Settings → General → Features → Issues** |
| The template doesn't appear when creating an issue | It must be committed to the default branch, in `.github/ISSUE_TEMPLATE/`. Check the file exists there |
| Images in the README don't show | Wrong path or file name case. Use a relative path like `docs/diagram.png`, matching upper and lower case exactly |
| A table in Markdown shows as text | Missing the separator line `\|---\|---\|`, or no empty line before the table |
| You committed a password by mistake | Change the password **immediately**: it's compromised, even in a private repository and even after you delete the file, because Git keeps history. Then remove the file |

### The work itself

| Problem | Likely cause and fix |
|---|---|
| You can't remember the details of an old problem for Task 2 | That's the lesson's point. Reconstruct what you can, reproduce it in the lab if possible (with a snapshot), and from now on write tickets as you go |
| Your work notes are long and unreadable | Short lines, one check per line, with time and result. Put conclusions in **bold** |
| The role-play user "doesn't cooperate" | Like real users. Ask open questions ("What do you see on the screen right now?"), and ask them to read things out word for word |
| Your KB article only works for you | You skipped steps that seem obvious to you. Have someone else follow it, and watch where they hesitate |
| Not sure if it's an incident or a problem | If one user is blocked now, it's an incident. If you're asking "why does this keep happening", it's a problem. Often you open both and link them |

---

## Answer key (for mentors)

1. Tier 1: first contact, common documented issues, logging and information gathering. Tier 2: deeper troubleshooting by experienced admins. Tier 3: specialists and engineers for complex or design-level issues (then the vendor).
2. Functional: to someone with more expertise. Hierarchical: to someone with more authority (decisions, money, priorities).
3. A clear summary, impact and priority, environment, exact errors, everything checked and its results, the current theory, and what the user has been told.
4. Incident: "I can't print". Request: "install Acrobat". Problem: "printing fails every Monday for everyone". Change: "install updates on the print server on Saturday".
5. An incident is resolved when service is restored (a workaround counts). A problem is resolved when the root cause is fixed so it can't recur.
6. Impact × urgency. P1: email down for the whole company. P4: one user wants a different keyboard layout.
7. Response time: until work starts and the user is told. Resolution time: until service is restored.
8. Only the user can confirm it works for them; you may have fixed a symptom, or a different problem.
9. What were you trying to do? What happens exactly, what's the error text? Since when? What changed? Just you or others? What did you try? How urgent is it?
10. Most problems follow a change (update, new device, password change, move), so it points straight to the likely cause.
11. Follow the identity verification procedure regardless of pressure: call back on a known number, or use the agreed verification. Urgency and authority are classic social engineering tools.
12. Identify the problem; form a theory; test it; plan the fix; implement and verify; document.
13. Work notes are internal technical notes; user-visible comments are written for the user, in plain language.
14. What, symptom, where/who, since when. "Outlook on Anna's laptop can't send mail (error 0x800CCC0F) since this morning's update".
15. KB article: a repeatable solution or how-to for colleagues or users. Runbook: exact steps for a routine or emergency operation.
16. Asking about an attempted solution instead of the real problem. "How do I turn off the firewall?" when the real problem is "the app can't reach the server".
17. Text is exact, searchable, can be copied into searches and docs, and doesn't hide details the person didn't think important.
18. Passwords, keys, tokens, recovery codes, public IP addresses, and personal data about users.

**Discussion:** a target like that rewards keeping tickets rather than solving them fast; users wait longer, Tier 2 gets problems late and with less time. Better: measure what users experience and balance several numbers: time to resolve by priority, SLA compliance, reopen rate (fixes that didn't fix), user satisfaction, first-contact resolution **for problems that are in the KB**, and quality of escalations (did Tier 2 have what they needed?). Encourage escalating at the right time, and turn repeated escalations into KB articles and training, so Tier 1 can solve more over time.
