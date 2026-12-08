# T4 · VS Code: Your Editor for Scripts and Configs

> 🚧 **Work in progress.** This guide is a draft under review. Content and steps may still change.

| | |
|---|---|
| **Type** | Toolkit guide · [all Toolkit guides](README.md) |
| **When** | Before [0A1](../0%20-%20Trainee/0A1%20Your%20First%20Script%20and%20Your%20First%20Backup.md), your first script. You'll use it for PowerShell, Ansible, Terraform and CI files in Levels 1 and 2 |
| **Time** | 45–60 minutes |
| **You will need** | Your host, `lab-ubu-01` with SSH and the SSH config from [T3](T3%20Terminal%20and%20Remote%20Access.md) |

## Why this tool

On a server you edit with `nano` or `vim` (0L1), and you should stay able to. But scripts and configuration files grow: 50 lines of Bash, a PowerShell module, an Ansible playbook, a Terraform project. A proper editor shows mistakes **before** you run them, finds text across files, and keeps your work organised.

**Visual Studio Code** (VS Code) is a free code editor from Microsoft, and the most common one among admins and engineers. It runs on Windows, macOS and Linux, and with **Remote - SSH** it edits files **directly on your VMs**.

### What you will have at the end

- VS Code with a small set of extensions for the course: Bash checks, PowerShell, YAML.
- Settings that prevent the classic "script works on Windows, fails on Linux" problem.
- A remote session to `lab-ubu-01`, editing and running your 0A1 script on the VM.
- The shortcuts you'll use every day.

---

## Step 1: Install

Download from the official site: [code.visualstudio.com/download](https://code.visualstudio.com/download).

| Host | How |
|---|---|
| **Windows** | The **User Installer**. Tick **Add "Open with Code" action** and **Add to PATH** |
| **macOS** | The `.zip` → move **Visual Studio Code** to **Applications**. Then **Command Palette** (`Cmd+Shift+P`) → **Shell Command: Install 'code' command in PATH** |
| **Ubuntu / Debian** | The `.deb` package: `sudo apt install ./code_*.deb`. It also adds Microsoft's repository, so `apt upgrade` updates VS Code |

Test from a terminal: `code --version`. `code .` opens the current folder.

**Telemetry:** VS Code sends usage data to Microsoft by default. To turn it off: **Settings** (`Ctrl+,`) → search `telemetry` → **Telemetry Level: off**.

## Step 2: A few good extensions

**Extensions** (`Ctrl+Shift+X`). Install only these for now:

| Extension | Publisher | For |
|---|---|---|
| **Remote - SSH** | Microsoft | Editing files on VMs (Step 4) |
| **PowerShell** | Microsoft | PowerShell scripts: highlighting, checks, running (0W1, Level 1) |
| **YAML** | Red Hat | Netplan (0L1), Ansible, CI files: highlights indentation mistakes |
| **ShellCheck** | timonwong | Checks Bash scripts as you type. Uses the same rules as [shellcheck.net](https://www.shellcheck.net/) |

Markdown (your notes and READMEs) is built in: `Ctrl+Shift+V` shows a preview.

> **Extensions run code on your computer.** Install few, from well-known publishers (look for the verified publisher badge and many installs). Remove those you don't use.

## Step 3: Settings that save you trouble

Open **Settings → Open Settings (JSON)** (the file icon at the top right of the Settings tab) and add inside the `{ }`:

```json
{
    "files.eol": "\n",
    "files.insertFinalNewline": true,
    "files.trimTrailingWhitespace": true,
    "editor.renderWhitespace": "boundary",
    "editor.rulers": [100],
    "[markdown]": { "files.trimTrailingWhitespace": false }
}
```

| Setting | Why |
|---|---|
| `files.eol: "\n"` | **The important one.** Windows ends lines with two characters (CR LF), Linux with one (LF). A Bash script saved with Windows line endings fails on Linux with strange errors like `bash\r: No such file or directory`. This makes every new file use Linux endings. The current file's ending is shown at the bottom right (`LF` or `CRLF`): click it to change |
| `insertFinalNewline`, `trimTrailingWhitespace` | Clean files; fewer meaningless differences in Git later |
| `renderWhitespace: boundary` | Shows spaces where they matter, such as indentation in YAML |
| `rulers` | A line at 100 characters, so long lines stay readable |

**Workspace Trust:** when you open a folder for the first time, VS Code asks whether you trust its authors. For your own folders, **Yes**. For a folder downloaded from the internet, **No**, until you've looked at it: an untrusted folder can't run tasks or extensions automatically.

## Step 4: Edit directly on a VM with Remote - SSH

1. `F1` (or `Ctrl+Shift+P`) → **Remote-SSH: Connect to Host…** → choose **`lab-ubu-01`**. VS Code reads your SSH config file from T3.
2. The first time, it installs a small **VS Code Server** on the VM (in `~/.vscode-server`). The bottom-left corner shows **SSH: lab-ubu-01** when connected.
3. **File → Open Folder** → `~/lab/scripts` (0A1).
4. Open `backup-lab.sh`. The file is on the VM, and so is the **terminal**: ``Ctrl+` `` opens a shell on `lab-ubu-01`. Run the script from there.

The server uses a few hundred MB of memory on the VM. On a VM with 1 GB (EL2), close the remote window when you're done: **File → Close Remote Connection**.

## Step 5: Let it find your mistakes

With the ShellCheck extension, open your 0A1 script and look at the **Problems** panel (`Ctrl+Shift+M`). Each warning has a code like `SC2086`, and a link explaining it. A typical first finding: a variable without quotes (`$FILE` instead of `"$FILE"`), which breaks on file names with spaces.

Fix the warnings one by one, and run the script after each change. A script with no ShellCheck warnings is a good habit for every script in the course.

---

## Check that it works

- [ ] `code --version` works in your terminal.
- [ ] The four extensions are installed, and nothing else you don't use.
- [ ] A new file shows `LF` at the bottom right.
- [ ] You connected to `lab-ubu-01` with Remote - SSH, edited `backup-lab.sh` and ran it in the integrated terminal.
- [ ] The Problems panel shows no ShellCheck warnings for your script, or you know why each remaining one is acceptable.

## Break it on purpose

1. In a remote session on `lab-ubu-01`, create `crlf-test.sh` with two lines: `#!/usr/bin/env bash` and `echo hello`. Click `LF` at the bottom right and change it to **CRLF**. Save, then `chmod +x crlf-test.sh && ./crlf-test.sh`. Read the error. Change it back to `LF` and run it again. You'll recognise this error for the rest of your career.
2. In a Netplan-like YAML file, indent one line with a **Tab** instead of spaces. What does the YAML extension say? Why does YAML care?

---

## Tips and Tricks (TaT)

### Useful tricks

| Shortcut | What it does |
|---|---|
| `Ctrl+P` | Open a file by typing part of its name |
| `Ctrl+Shift+P` or `F1` | Command palette: every command |
| ``Ctrl+` `` | Show or hide the terminal |
| `Ctrl+Shift+F` | Search (and replace) in all files of the folder |
| `Ctrl+/` | Comment or uncomment the selected lines |
| `Alt+Click`, or `Ctrl+Alt+↓` | Multiple cursors: edit several lines at once |
| `Alt+↑` / `Alt+↓` | Move the current line up or down |
| `Ctrl+Shift+V` | Markdown preview |
| `Ctrl+K Z` | Zen mode: just the code, nothing else |

On macOS, use `Cmd` instead of `Ctrl`.

**Source Control** (left bar): VS Code has Git built in. You'll use it when you learn Git in Level 1.

### Fun facts

- **VS Code and Visual Studio are different products.** Visual Studio is Microsoft's big development environment from 1997. VS Code, released in 2015, is a much lighter editor that shares little more than the name.
- **VS Code is built with web technology.** It runs on Electron, which combines the Chromium browser engine and Node.js, so the editor is, in a sense, a web page running on your desktop.
- **Its editor component powers other tools.** The part that edits text, called Monaco, is also used in many web-based code editors, so you've probably used it in a browser without knowing.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "What tools do you use for scripting?" | "VS Code with ShellCheck for Bash and the PowerShell extension, and Remote - SSH to edit directly on servers. On servers without it I'm comfortable with `vim` and `nano`. I keep scripts free of ShellCheck warnings." |
| "A Bash script works on one machine and fails on another with a strange error. What do you check?" | "Line endings first, if it was edited on Windows: `bash\r: No such file` is the classic symptom. Then the interpreter version, paths, and permissions. I set my editor to Linux line endings after hitting this in my lab." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| `code: command not found` | Not added to `PATH`. Windows: reinstall with **Add to PATH**. macOS: the **Shell Command** from Step 1 |
| Remote - SSH: *Could not establish connection* | Test `ssh lab-ubu-01` in a terminal first. If that works, open **Output → Remote - SSH** for details |
| Remote - SSH asks for a password every time | It doesn't use your SSH config or key. Check **Remote.SSH: Config File** in Settings points to your `~/.ssh/config` |
| The remote server fails to install | The VM has no internet (it downloads the server) or no free disk space (`df -h`) |
| A script fails with `$'\r': command not found` | CRLF line endings. Click `CRLF` at the bottom right → `LF`, save. Or on the VM: `sed -i 's/\r$//' script.sh` |
| ShellCheck extension shows nothing | The file isn't recognised as a shell script: add the shebang line `#!/usr/bin/env bash` at the top, or choose **Shell Script** at the bottom right |

## Official documentation

- [VS Code documentation](https://code.visualstudio.com/docs) · [Download](https://code.visualstudio.com/download) · [Setup overview](https://code.visualstudio.com/docs/setup/setup-overview) · [Telemetry](https://code.visualstudio.com/docs/getstarted/telemetry) · [Workspace Trust](https://code.visualstudio.com/docs/editor/workspace-trust)
- [Remote development using SSH](https://code.visualstudio.com/docs/remote/ssh) · [Integrated terminal](https://code.visualstudio.com/docs/terminal/basics) · [Extension Marketplace](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace) · [Keyboard shortcuts](https://code.visualstudio.com/docs/getstarted/keybindings)
- [PowerShell in VS Code](https://code.visualstudio.com/docs/languages/powershell) · [Markdown in VS Code](https://code.visualstudio.com/docs/languages/markdown) · [Source control](https://code.visualstudio.com/docs/sourcecontrol/overview)
- [ShellCheck](https://www.shellcheck.net/)
