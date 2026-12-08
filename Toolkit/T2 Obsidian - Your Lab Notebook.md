# T2 · Obsidian: Your Lab Notebook

> 🚧 **Work in progress.** This guide is a draft under review. Content and steps may still change.

| | |
|---|---|
| **Type** | Toolkit guide · [all Toolkit guides](README.md) |
| **When** | Before [0C1](../0%20-%20Trainee/0C1%20Virtualize%20Everything.md). Your notes grow with every lesson, and become your lab README in [0O1](../0%20-%20Trainee/0O1%20How%20IT%20Support%20Works.md) and [0X](../0%20-%20Trainee/0X%20Capstone%20-%20Your%20Documented%20Home%20Lab.md) |
| **Time** | 45–60 minutes |
| **You will need** | Your computer |

## Why this tool

Admins write things down: what exists, how it's built, how a problem was fixed, what changed and when. Three months from now you won't remember the IP of your backup VM or the command that fixed SSH, but your notes will. Good notes are also what you show at an interview, and in 0X they become your lab's documentation.

**Obsidian** is a notes app that works on plain **Markdown** files in a normal folder on your disk:

- **Your files stay yours.** Notes are `.md` text files you can open with any editor, copy, back up, or put into Git. Nothing is locked into an app or a cloud.
- **Markdown is the admin's format.** GitHub READMEs, wikis, runbooks and this course are all written in it. Learning it now pays off in 0O1 and every job after.
- **Links between notes** make a small wiki of your lab: the VM note links to the network note, the runbook links to the VM.

Obsidian is **free to use**, but it isn't open source. If you'd rather use another Markdown editor, you can: everything in this guide except the Obsidian menus works in any of them, because the notes are just files.

### What you will have at the end

- A **vault** `homelab-notes` with a folder layout for the course.
- Three **templates**: a lesson note, a runbook, and a daily lab log.
- Your first notes: the lab overview, and a note for lesson 0C1.
- Settings that keep your notes **readable on GitHub** later.
- A tested backup of the vault.

---

## Step 1: Install

Download only from the official site: [obsidian.md/download](https://obsidian.md/download). Installers exist for Windows, macOS and Linux (AppImage, `.deb`, Flatpak and Snap). Mobile apps exist too, but you don't need them.

## Step 2: Create the vault

A **vault** is simply a folder Obsidian works in. Start Obsidian → **Create new vault**:

- **Name:** `homelab-notes`
- **Location:** your documents folder (not inside a VM folder, and not in the same place as your KeePassXC database).

Obsidian creates the folder and a hidden `.obsidian` subfolder for its own settings.

## Step 3: Settings that matter

Open **Settings** (gear icon, bottom left):

| Where | Setting | Why |
|---|---|---|
| **Files and links** | **Use \[\[Wikilinks\]\]: Off** | Links are written as standard Markdown `[text](file.md)`, which GitHub understands. Your notes will work in the `homelab` repository (0O1) without changes |
| **Files and links** | **New link format: Relative path to file** | Links keep working when the folder is opened by another tool |
| **Files and links** | **Default location for new attachments: In the folder specified below** → `Attachments` | Pasted screenshots and diagrams don't clutter your notes |
| **Editor** | **Show line numbers: On** (optional) | Easier to talk about config files |
| **Core plugins** | **Templates: On**, **Daily notes: On** | Used in Steps 5 and 6 |
| **Community plugins** | **Leave Restricted mode on** for now | Community plugins are written by third parties and can access your files. Add them later, few and carefully |

## Step 4: Create the folder layout

Right-click in the file list → **New folder**:

```
homelab-notes/
├── Lab/                 ← what your lab IS: the documentation
│   ├── README.md          overview, inventory, IP plan, naming scheme
│   ├── Network.md         the network diagram and addresses
│   └── VMs/               one note per machine: lab-ubu-01.md, lab-win-01.md…
├── Lessons/             ← what you LEARNED: one note per lesson
├── Runbooks/            ← how to DO things: step-by-step fixes and procedures
├── Log/                 ← what you DID: daily lab log, created automatically
├── Templates/           ← the templates from Step 5
└── Attachments/         ← screenshots and diagrams
```

The split matters at work too: **documentation** describes systems as they are now; **runbooks** describe how to do something; **logs** record what happened.

## Step 5: Learn Markdown in ten minutes

Create a note `Lab/README.md` and try each line. Switch between editing and reading view with `Ctrl+E`.

| You type | You get |
|---|---|
| `# Title`, `## Section`, `### Subsection` | Headings |
| `**bold**`, `*italic*` | **bold**, *italic* |
| `- item` | A bullet list |
| `1. step` | A numbered list |
| `- [ ] task` | A checkbox you can tick |
| `` `ip -br a` `` | Inline code: commands, file names, IPs |
| Three backticks, then `bash`, on their own line, the commands, then three backticks | A code block. **Every command you run goes in one**, so you can copy it back exactly |
| `[0C1 lesson](../Lessons/0C1%20Virtualize%20Everything.md)` | A link to another note. Typing `[[` lets Obsidian pick the note for you, and with the setting from Step 3 it writes a Markdown link |
| `\| VM \| IP \|` and `\|---\|---\|` on the next line | A table |
| `> [!warning] Snapshot first` | A **callout**: a highlighted box. Also `[!note]`, `[!tip]`, `[!danger]` |
| Paste a screenshot (`Ctrl+V`) | The image is saved in `Attachments/` and shown in the note |

## Step 6: Templates

Create these three notes in `Templates/`. Text in `{{double braces}}` is filled in automatically when you insert a template.

**`Templates/Lesson note.md`**

~~~markdown
# {{title}}

Started: {{date}}

## What I built
-

## Commands I want to remember
```bash

```

## Problems I hit and how I fixed them
| Problem | Cause | Fix |
|---|---|---|
|  |  |  |

## Interview answer in my own words
>

## Done when
- [ ] All tasks done
- [ ] Snapshot taken: `<ID>-done`
~~~

**`Templates/Runbook.md`** (the knowledge-base format from 0O1)

~~~markdown
# {{title}}

> Last tested: {{date}}

## When to use this

## Before you start

## Steps
1.

## Check that it worked

## If it didn't work
~~~

**`Templates/Daily log.md`**

~~~markdown
# Lab log {{date}}

## Done today
-

## Changed (machine, what, why)
-

## Open questions / next time
- [ ]
~~~

**Settings → Templates → Template folder location:** `Templates`.
**Settings → Daily notes → New file location:** `Log` · **Template file location:** `Templates/Daily log`.

To use a template: create a note, then open the command palette (`Ctrl+P`) → **Templates: Insert template**. For the daily log, click **Open today's daily note** in the left ribbon (calendar icon).

## Step 7: Write your first notes

1. **`Lab/README.md`**: a short overview: what your lab is for, which host computer, the VMs you have or plan (from 0C1), and the IP plan table. Add one line: **"Passwords: KeePassXC database `homelab.kdbx`, never in these notes."**
2. **`Lessons/0C1 Virtualize Everything.md`**: insert the *Lesson note* template, and fill it in while you go through 0C1.
3. **Today's daily log**: one line on what you set up today.

From now on, after each study session: one line in the daily log, and anything worth remembering in the lesson note or a runbook.

## Step 8: Back it up

The vault is a normal folder, so back it up like any folder:

- Copy `homelab-notes` to the same USB stick or disk as your KeePassXC backup (**but** as separate files: the notes are not encrypted).
- Or include it in your backup plan from [0A1](../0%20-%20Trainee/0A1%20Your%20First%20Script%20and%20Your%20First%20Backup.md).
- Later, when you learn Git (Level 1), the vault can become a Git repository, and your finished lab documentation can live in your `homelab` repository on GitHub.

**Accidentally deleted a note?** Obsidian's **File recovery** core plugin keeps snapshots of recent changes: **Settings → File recovery → View**. And deleted files go to your system's trash by default.

Obsidian's paid **Sync** service is not needed for the course.

---

## Check that it works

- [ ] The vault `homelab-notes` has the folder layout from Step 4.
- [ ] Wikilinks are off: a link you insert with `[[` appears as `[text](file.md)` in the source.
- [ ] Inserting the *Lesson note* template fills in the title and date.
- [ ] Today's daily note is created in `Log/` from the template.
- [ ] `Lab/README.md` exists, and says where passwords are kept without containing any.
- [ ] A backup copy of the vault exists on another drive.

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| `Ctrl+O` | Quick switcher: open any note by typing part of its name |
| `Ctrl+P` | Command palette: every Obsidian command, searchable |
| `Ctrl+Shift+F` | Search in all notes. Find that command you used two weeks ago: `"netplan apply"` |
| `Ctrl+E` | Switch between editing and reading view |
| Drag a note into another note | Creates a link to it |
| **Outline** (right sidebar) | The headings of a long note, clickable |
| **Graph view** (left ribbon) | A map of how your notes link to each other. After a few lessons, your lab looks like a network diagram |
| Copy a whole lesson's commands at once | Put them in one code block; the copy icon on the block copies them all |

### Fun facts

- **Markdown was created in 2004** by John Gruber, with help from Aaron Swartz, so that people could write for the web in plain text that's still easy to read without being converted.
- **This course is written in Obsidian.** Every lesson you read is a Markdown file in an Obsidian vault, published to GitHub as it is.
- **Admins have kept "lab notebooks" for decades,** long before apps: paper notebooks next to the server, with dates, changes and phone numbers. The format changed; the habit didn't.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "How do you document your work?" | "In Markdown, organised as documentation, runbooks and a log. In my lab I keep a notes vault: a README with inventory, IP plan and naming scheme, a note per machine, runbooks for every fix I had to look up twice, and a daily log of changes. No passwords in documentation: it says where they're stored." |
| "Tell me about a problem you solved." | "I can show my notes on it: what I saw, what I tried, what fixed it, and the runbook I wrote afterwards so it takes two minutes next time." Having real notes makes this question easy, and interviewers can tell. |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| Links look like `[[note]]` and don't work on GitHub | Wikilinks are still on. Turn them off (Step 3). Existing links: change them by hand, or let Obsidian update them by renaming the linked note once |
| Template inserts nothing, or "no template folder" | The template folder isn't set: **Settings → Templates → Template folder location** |
| A pasted image doesn't show on GitHub later | It's in `Attachments/`, which wasn't uploaded with the note, or its name has spaces in a link GitHub can't read. Upload the folder too |
| A code block shows as normal text | The three backticks must be on their own line, at the start of the line, and closed with three more |
| Notes disappeared | Check that you opened the right vault (**Open another vault** in the bottom-left menu), then the system trash and **File recovery** |
| Two notes with the same name in different folders | Allowed, but confusing. Use unique names, for example `lab-ubu-01.md`, not `notes.md` |

## Official documentation

- [Obsidian download](https://obsidian.md/download) · [Obsidian Help](https://obsidian.md/help/) · [Download and install](https://obsidian.md/help/install) · [Create a vault](https://obsidian.md/help/vault) · [How Obsidian stores data](https://obsidian.md/help/data-storage)
- [Basic formatting syntax](https://obsidian.md/help/syntax) · [Internal links](https://obsidian.md/help/links) · [Callouts](https://obsidian.md/help/callouts) · [Properties](https://obsidian.md/help/properties)
- Core plugins: [Templates](https://obsidian.md/help/plugins/templates) · [Daily notes](https://obsidian.md/help/plugins/daily-notes) · [Search](https://obsidian.md/help/plugins/search) · [Graph view](https://obsidian.md/help/plugins/graph) · [File recovery](https://obsidian.md/help/plugins/file-recovery)
- [Back up your Obsidian files](https://obsidian.md/help/backup) · [Plugin security](https://obsidian.md/help/plugin-security)
- [GitHub: basic writing and formatting syntax](https://docs.github.com/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax): how your notes will look on GitHub
