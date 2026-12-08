# EL3 · Lab Command Center: Control the Whole Lab from One Script

> 🚧 **Work in progress.** This lab is a draft under review. Content, commands and tasks may still change.

| | |
|---|---|
| **Type** | Extra lab (optional) · [all extra labs](README.md) |
| **Best time** | After [0L2](../0%20-%20Trainee/0L2%20The%20Linux%20Command%20Line.md) (Linux or macOS host) or [0A1](../0%20-%20Trainee/0A1%20Your%20First%20Script%20and%20Your%20First%20Backup.md); on a Windows host, any time after [0W1](../0%20-%20Trainee/0W1%20Windows%20Basics.md) |
| **Time** | 2–3 hours |
| **You will need** | Your host and the lab VMs. Nothing to install |

## The problem

Every study session starts the same way: open VirtualBox, start three VMs one by one, wait, find which one is still booting. Before every risky change you click through three snapshot dialogs. At the end you shut down each VM separately. That's ten minutes of clicking a day, and the reason many people skip snapshots.

### What you will have at the end

A script on your **host**, `lab.sh` (Linux and macOS) or `lab.ps1` (Windows), that does:

| Command | Does |
|---|---|
| `lab status` | Every lab VM, its state, and whether SSH or RDP answers |
| `lab start` | Starts all VMs headless, in the right order |
| `lab stop` | Shuts all VMs down cleanly, in reverse order, and waits until they're off |
| `lab snapshot <name>` | Takes a snapshot of every VM with the same name |
| `lab ssh <vm>` | Shortcut to SSH into a Linux VM |

---

## How it works

**VBoxManage** is VirtualBox's command-line tool. Everything the GUI does, it does too, and more. A script just calls it for each VM.

| What you want | VBoxManage command |
|---|---|
| List all VMs / running VMs | `VBoxManage list vms` / `VBoxManage list runningvms` |
| A VM's state, in a script-friendly form | `VBoxManage showvminfo NAME --machinereadable` → a line `VMState="running"` (or `poweroff`, `saved`, `paused`, `aborted`) |
| Start without a window | `VBoxManage startvm NAME --type headless` |
| Shut down cleanly (like pressing the power button once) | `VBoxManage controlvm NAME acpipowerbutton` |
| Save the state (like hibernate) | `VBoxManage controlvm NAME savestate` |
| Pull the plug | `VBoxManage controlvm NAME poweroff` |
| Take a snapshot | `VBoxManage snapshot NAME take "SNAPNAME" --description "text"` |
| List snapshots | `VBoxManage snapshot NAME list` |

**Start order matters.** In the course lab, `lab-ubd-01` is the backup target for `lab-ubu-01` (0A1), so it starts first and stops last. Windows starts last because it takes longest and isn't needed by the others.

**Clean shutdown matters.** `acpipowerbutton` asks the guest OS to shut down, just like pressing a PC's power button: services stop, files are written. `poweroff` is pulling the cable. The script uses the clean way, and waits up to two minutes per VM.

---

## Steps

### Step 1: Make VBoxManage easy to call

- **Linux:** `vboxmanage` and `VBoxManage` are already in your `PATH`.
- **macOS:** `VBoxManage` is already in your `PATH` after installing VirtualBox.
- **Windows:** add VirtualBox's folder to your user `PATH` once, in PowerShell:

  ```powershell
  [Environment]::SetEnvironmentVariable('Path', $env:Path + ';C:\Program Files\Oracle\VirtualBox', 'User')
  ```

  Close and reopen the terminal. Test: `VBoxManage --version`.

Test on any host:

```bash
VBoxManage list vms
VBoxManage showvminfo lab-ubu-01 --machinereadable | grep -i vmstate     # Windows: | Select-String VMState
```

### Step 2: The script for Linux and macOS hosts

Save it as `~/bin/lab` (create the folder; Ubuntu and many Linux systems add `~/bin` to `PATH` at login. On macOS, add `export PATH="$HOME/bin:$PATH"` to `~/.zshrc`). Make it executable: `chmod +x ~/bin/lab`.

```bash
#!/usr/bin/env bash
# lab: start, stop, snapshot and check the whole home lab from the host.
# Usage: lab status | start | stop | snapshot <name> | ssh <vm>
set -euo pipefail

# --- Settings: VMs in START order, with their Host-only IP and management port ---
VMS=(lab-ubd-01 lab-ubu-01 lab-win-01)
declare_ip() {
    case "$1" in
        lab-ubu-01) echo "192.168.56.10 22" ;;
        lab-ubd-01) echo "192.168.56.11 22" ;;
        lab-win-01) echo "192.168.56.20 3389" ;;
        *)          echo "" ;;
    esac
}
SSH_USER="${LAB_USER:-$USER}"           # your user name in the VMs, if different: export LAB_USER=name
SHUTDOWN_WAIT=120                       # seconds to wait for each VM to power off

VBM=$(command -v VBoxManage || command -v vboxmanage) || { echo "VBoxManage not found"; exit 1; }

state() {
    "$VBM" showvminfo "$1" --machinereadable 2>/dev/null | awk -F'"' '/^VMState=/{print $2}'
}

port_open() {                            # port_open IP PORT: true if the TCP port answers
    if command -v nc >/dev/null; then nc -z -w 2 "$1" "$2" 2>/dev/null
    else timeout 2 bash -c "exec 3<>/dev/tcp/$1/$2" 2>/dev/null; fi
}

cmd_status() {
    printf '%-12s %-10s %-16s %s\n' VM STATE ADDRESS SERVICE
    for vm in "${VMS[@]}"; do
        read -r ip port <<< "$(declare_ip "$vm")"
        svc="-"
        if [ "$(state "$vm")" = running ] && [ -n "${ip:-}" ]; then
            port_open "$ip" "$port" && svc="port $port open" || svc="port $port closed"
        fi
        printf '%-12s %-10s %-16s %s\n' "$vm" "$(state "$vm")" "${ip:--}" "$svc"
    done
}

cmd_start() {
    for vm in "${VMS[@]}"; do
        case "$(state "$vm")" in
            running) echo "$vm: already running" ;;
            *)       echo "$vm: starting"; "$VBM" startvm "$vm" --type headless > /dev/null; sleep 15 ;;
        esac
    done
    cmd_status
}

cmd_stop() {
    for (( i=${#VMS[@]}-1; i>=0; i-- )); do            # reverse order
        vm="${VMS[$i]}"
        [ "$(state "$vm")" = running ] || { echo "$vm: $(state "$vm")"; continue; }
        echo "$vm: shutting down"
        "$VBM" controlvm "$vm" acpipowerbutton
        for (( t=0; t<SHUTDOWN_WAIT; t+=5 )); do
            [ "$(state "$vm")" = running ] || break
            sleep 5
        done
        echo "$vm: $(state "$vm")"
    done
}

cmd_snapshot() {
    local name="${1:?Usage: lab snapshot <name>}"
    for vm in "${VMS[@]}"; do
        echo "$vm: snapshot '$name'"
        "$VBM" snapshot "$vm" take "$name" --description "lab script, $(date '+%F %H:%M')" > /dev/null
    done
}

cmd_ssh() {
    local vm="${1:?Usage: lab ssh <vm>}"
    read -r ip _ <<< "$(declare_ip "$vm")"
    [ -n "${ip:-}" ] || { echo "Unknown VM: $vm"; exit 1; }
    exec ssh "${SSH_USER}@${ip}"
}

case "${1:-status}" in
    status)   cmd_status ;;
    start)    cmd_start ;;
    stop)     cmd_stop ;;
    snapshot) cmd_snapshot "${2:-}" ;;
    ssh)      cmd_ssh "${2:-}" ;;
    *)        echo "Usage: lab status | start | stop | snapshot <name> | ssh <vm>"; exit 1 ;;
esac
```

A function with `case` is used for the IP table instead of an associative array, because macOS still ships Bash 3, which doesn't have them.

### Step 3: The script for Windows hosts

Save it as `C:\Users\<you>\bin\lab.ps1`. Run it as `powershell -ExecutionPolicy Bypass -File $HOME\bin\lab.ps1 status`, or follow the tip in Step 4 to make it shorter.

```powershell
# lab.ps1: start, stop, snapshot and check the whole home lab from the host.
# Usage: lab.ps1 status | start | stop | snapshot <name> | ssh <vm>
param([string]$Command = 'status', [string]$Arg)

# --- Settings: VMs in START order ---
$Vms = @(
    @{ Name = 'lab-ubd-01'; Ip = '192.168.56.11'; Port = 22 },
    @{ Name = 'lab-ubu-01'; Ip = '192.168.56.10'; Port = 22 },
    @{ Name = 'lab-win-01'; Ip = '192.168.56.20'; Port = 3389 }
)
$SshUser = if ($env:LAB_USER) { $env:LAB_USER } else { $env:USERNAME }
$ShutdownWait = 120
$Vbm = 'VBoxManage'

function Get-VmState($name) {
    $line = & $Vbm showvminfo $name --machinereadable 2>$null | Select-String '^VMState='
    if ($line) { ($line -split '"')[1] } else { 'unknown' }
}

function Show-Status {
    foreach ($vm in $Vms) {
        $st = Get-VmState $vm.Name
        $svc = '-'
        if ($st -eq 'running') {
            $ok = (Test-NetConnection $vm.Ip -Port $vm.Port -WarningAction SilentlyContinue).TcpTestSucceeded
            $svc = "port $($vm.Port) " + $(if ($ok) { 'open' } else { 'closed' })
        }
        '{0,-12} {1,-10} {2,-16} {3}' -f $vm.Name, $st, $vm.Ip, $svc
    }
}

switch ($Command) {
    'status' { Show-Status }
    'start' {
        foreach ($vm in $Vms) {
            if ((Get-VmState $vm.Name) -eq 'running') { "$($vm.Name): already running"; continue }
            "$($vm.Name): starting"
            & $Vbm startvm $vm.Name --type headless | Out-Null
            Start-Sleep -Seconds 15
        }
        Show-Status
    }
    'stop' {
        for ($i = $Vms.Count - 1; $i -ge 0; $i--) {
            $name = $Vms[$i].Name
            if ((Get-VmState $name) -ne 'running') { "${name}: $(Get-VmState $name)"; continue }
            "${name}: shutting down"
            & $Vbm controlvm $name acpipowerbutton
            for ($t = 0; $t -lt $ShutdownWait -and (Get-VmState $name) -eq 'running'; $t += 5) { Start-Sleep -Seconds 5 }
            "${name}: $(Get-VmState $name)"
        }
    }
    'snapshot' {
        if (-not $Arg) { 'Usage: lab.ps1 snapshot <name>'; exit 1 }
        foreach ($vm in $Vms) {
            "$($vm.Name): snapshot '$Arg'"
            & $Vbm snapshot $vm.Name take $Arg --description "lab script, $(Get-Date -Format 'yyyy-MM-dd HH:mm')" | Out-Null
        }
    }
    'ssh' {
        $vm = $Vms | Where-Object Name -eq $Arg
        if (-not $vm) { "Unknown VM: $Arg"; exit 1 }
        ssh "$SshUser@$($vm.Ip)"
    }
    default { 'Usage: lab.ps1 status | start | stop | snapshot <name> | ssh <vm>'; exit 1 }
}
```

### Step 4: Make it a one-word command

- **Linux / macOS:** `lab status` already works if `~/bin` is in your `PATH`.
- **Windows:** add a function to your PowerShell profile (`notepad $PROFILE`, create it if it doesn't exist):

  ```powershell
  function lab { powershell -NoProfile -ExecutionPolicy Bypass -File "$HOME\bin\lab.ps1" @args }
  ```

  Open a new terminal: now `lab status`, `lab start`, `lab snapshot before-0S1` work.

### Step 5: Use it for a week

- Start every study session with `lab start` and end it with `lab stop`.
- Before every lesson: `lab snapshot before-<lesson>`. After: `lab snapshot <lesson>-done`.
- When something doesn't answer, `lab status` tells you whether the VM is off, still booting, or running with a closed port.

---

## Check that it works

- [ ] `lab status` shows every VM, its state, and whether SSH/RDP answers.
- [ ] `lab start` starts all VMs headless in order, and `lab stop` shuts them down cleanly (in VirtualBox, their state is *Powered Off*, not *Aborted*).
- [ ] `lab snapshot test` creates a snapshot named `test` on every VM (check with `VBoxManage snapshot lab-ubu-01 list`). Delete the test snapshots afterwards.
- [ ] `lab ssh lab-ubu-01` logs you in.

## Break it on purpose

1. Add a VM name that doesn't exist (`lab-xyz-99`) to the list and run `lab start`. What happens? Make the script handle it: skip unknown VMs with a clear message (hint: `VBoxManage showvminfo` fails for them).
2. Start `lab-ubu-01`, log in, and make it ignore the power button for 10 minutes: `sudo systemd-inhibit --what=handle-power-key sleep 600`. Run `lab stop` on the host. Does the script give up after two minutes? What should it do then? Add an option `lab stop --force` that uses `poweroff` for VMs still running after the timeout.

---

## Tips and Tricks (TaT)

### Useful tricks

| Trick | What it does |
|---|---|
| `VBoxManage list runningvms` | Quick check before you close the laptop lid |
| `VBoxManage list vms --long \| grep -E '^Name:\|^State:'` | Name and state of every VM |
| `VBoxManage snapshot NAME delete "SNAPNAME"` | Deletes one snapshot (merges it). Add a `lab cleanup` command for old ones |
| `VBoxManage modifyvm NAME --groups "/lab"` | Puts VMs into a group in the VirtualBox Manager; right-click the group to start them all from the GUI |
| `VBoxManage startvm NAME --type separate` | Starts headless, but you can still open a window later from the Manager |
| Autostart at host boot | VirtualBox can start VMs as a service when the host boots: see *Starting Virtual Machines During System Boot* in the manual. Useful for an always-on home server |

### Fun facts

- **Almost every big cloud started as a script around a hypervisor.** Before cloud consoles existed, admins controlled their virtual machines with shell scripts around command-line tools, like this one. Tools like Vagrant and Terraform (lesson 2A2) grew out of the same idea.
- **"ACPI" is why a single power-button press can shut down a PC cleanly.** The Advanced Configuration and Power Interface standard, from 1996, lets the hardware tell the operating system "the button was pressed", instead of cutting power. `acpipowerbutton` sends exactly that signal to the VM.

### Tip: say it in an interview

| They ask | You can say |
|---|---|
| "Have you automated anything in your lab?" | "I wrote a small script on my host that starts my lab VMs in the right order, shuts them down cleanly with a timeout, takes a snapshot of all of them before changes, and checks whether SSH and RDP answer. It made me take snapshots much more often, because it's one command." |
| "What's the difference between shutting down and powering off a VM?" | "A shutdown sends the ACPI power-button signal so the guest stops its services and writes its files. Power-off is like pulling the cable: fast, but it can lose data or corrupt files. I always shut down, and only power off when the guest doesn't respond." |

---

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| `VBoxManage: command not found` / not recognized | Not in `PATH` ([Step 1](#step-1-make-vboxmanage-easy-to-call)). Open a new terminal after changing it |
| `Could not find a registered machine named …` | The VM name in the script differs from VirtualBox (check upper and lower case with `VBoxManage list vms`) |
| `lab stop` waits the full two minutes and the VM is still running | The guest ignores ACPI: no ACPI support, the login screen blocks it (rare on Windows with unsaved work), or a shutdown inhibitor. Shut it down from inside, or `VBoxManage controlvm NAME poweroff` |
| `status` shows the port as closed although the VM runs | The VM is still booting, the service isn't running, or a firewall blocks it (ping and RDP rules from 0W1, `ufw` from 0S1) |
| Windows: `running scripts is disabled on this system` | Use the `-ExecutionPolicy Bypass` form, or the profile function from Step 4 |
| Snapshot fails with `VBOX_E_INVALID_VM_STATE` | The VM is in a state where snapshots aren't allowed (for example, starting up or aborted). Wait, or start it first |

## Official documentation

- VirtualBox manual: [`VBoxManage` overview](https://www.virtualbox.org/manual/topics/vboxmanage.html) · [`list`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-list) · [`showvminfo`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-showvminfo) · [`startvm`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-startvm) · [`controlvm`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-controlvm) · [`snapshot`](https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-snapshot)
- [Headless mode](https://www.virtualbox.org/manual/topics/remotevm.html#headless-mode) · [VM groups](https://www.virtualbox.org/manual/topics/working-with-vms.html#gui-vmgroups) · [Starting VMs during host boot](https://www.virtualbox.org/manual/topics/AdvancedTopics.html#autostart)
