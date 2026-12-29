# Linux Administration Fundamentals

> Project TITAN — Cloud Infrastructure Engineering  
> Lab: Ubuntu 24.04.5 LTS on WSL 2 (Windows 11). This is a personal lab, not a production server.

## Learning objectives

- Navigate and inspect Linux.
- Understand the filesystem, users, groups and permissions.
- Manage directories and files.
- Run basic administration commands and interpret their output.

## 1. Verify the environment

Commands practised:

```bash
whoami
hostname
uname -r
cat /etc/os-release
pwd
df -h
free -h
id
```

| Command | Purpose |
|---|---|
| `whoami` | Prints the current username. |
| `hostname` | Prints the system hostname. |
| `uname -r` | Prints the running kernel release. |
| `cat /etc/os-release` | Displays distribution information. |
| `pwd` | Prints the current working directory. |
| `df -h` | Shows filesystem capacity and usage in human-readable units. |
| `free -h` | Shows memory and swap usage. |
| `id` | Shows UID, primary group and supplementary groups. |

### Lab observations

- Ubuntu 24.04.5 LTS on WSL 2.
- Kernel string included `microsoft-standard-WSL2`.
- Linux username: `shakir`.
- User belongs to the `sudo` group.
- WSL exposes multiple mounted filesystems. A small auxiliary mount being full does not automatically mean the main root filesystem is full; inspect the relevant mount point.

## 2. Linux filesystem

| Path | Meaning |
|---|---|
| `/` | Filesystem root; top of the directory tree. |
| `/home` | Contains regular users' home directories. |
| `/home/shakir` | Lab user's home directory. |
| `/root` | Root administrator account's home directory. |
| `/etc` | System configuration files. |
| `/var` | Variable data, often logs and application state. |
| `/tmp` | Temporary files. |

**Important:** `/` and `/root` are not the same. `/root` is a directory inside `/`.

Inspect permissions and ownership:

```bash
ls -ld /home/shakir
ls -ld /root
```

Example permission strings observed:

```text
drwxr-x--- ... shakir shakir ... /home/shakir
drwx------ ... root root ... /root
```

The owner and group columns show ownership. The permission string shows who can read, write or traverse the directory.

## 3. Directories

```bash
cd ~
mkdir projects
mkdir -p ~/titan/{scripts,logs,backups,reports}
pwd
ls -la
```

- `cd ~`: change to the current user's home directory.
- `mkdir`: create a directory.
- `mkdir -p`: create parent directories as needed and tolerate an existing target directory.
- `pwd`: print the current location.
- `ls -la`: list entries, including hidden ones, with details.
- `~`: shorthand for the current user's home directory.
- Brace expansion `{scripts,logs}` expands into multiple directory names in the shell.

Created structure:

```text
/home/shakir/titan/
├── scripts/
├── logs/
├── backups/
└── reports/
```

## 4. Files

Commands practised:

```bash
nano server_inventory.txt
cp server_inventory.txt ~/titan/backups/
mv server_inventory.txt linux_server_inventory.txt
cat linux_server_inventory.txt
```

- `nano`: terminal text editor.
- `cp`: copies a file; the original remains.
- `mv`: moves or renames a file.
- `cat`: prints file contents.

Nano shortcuts:

| Shortcut | Action |
|---|---|
| Ctrl+O | Save (Write Out). |
| Enter | Confirm filename. |
| Ctrl+X | Exit. |
| Ctrl+K | Cut current line. |

Inventory file used:

```text
Server name: TITAN-LINUX-01
Operating system: Ubuntu 24.04
Environment: Development
Role: Infrastructure Administration
```

## 5. Users, groups and sudo

The `id` command showed UID 1000 for the lab user and membership in groups including `sudo`.

- A **user** is an account identity.
- A **group** allows permissions to be assigned to multiple users.
- **sudo** lets an authorised user run permitted commands with elevated privileges.

Use elevated privileges only when needed; do not prepend sudo to every command.

## 6. Linux permissions

Permission classes: user/owner (`u`), group (`g`), others (`o`).

Permission bits: read (`r` = 4), write (`w` = 2), execute (`x` = 1). Numeric modes add the relevant bits for each class.

| Mode | Owner | Group | Others |
|---|---|---|---|
| `644` | read, write | read | read |
| `744` | read, write, execute | read | read |
| `700` | read, write, execute | none | none |

```bash
chmod 644 filename
chmod 744 script.sh
ls -l filename
```

For regular files, execute permission allows execution (subject to interpreter and other requirements). For directories, execute permission allows traversal/search.

## 7. First Bash script

File: `~/titan/scripts/server_health.sh`

```bash
#!/bin/bash

echo "================================"
echo "TITAN SERVER HEALTH CHECK"
echo "================================"

echo "Hostname:"
hostname

echo "System uptime:"
uptime

echo "Disk utilisation:"
df -h /

echo "Memory utilisation:"
free -h

echo "Health check completed."
```

Run using Bash:

```bash
bash ~/titan/scripts/server_health.sh
```

Or make it executable and run directly:

```bash
chmod 744 ~/titan/scripts/server_health.sh
~/titan/scripts/server_health.sh
```

- `#!/bin/bash` is the shebang; it identifies the interpreter for direct execution.
- `echo` prints text.
- `uptime` shows uptime and load information.
- `df -h /` checks usage for the filesystem containing root.
- `free -h` reports memory usage.

`bash script.sh` explicitly invokes Bash and does not require the execute bit. Direct execution requires execute permission and a usable shebang.

## 8. Operational context

These exercises use WSL 2. They teach real Linux commands and operational concepts, but this environment is not a production server. Hostname, disk layout, memory and uptime are specific to this lab.

In a workplace, confirm the target host and environment, change approval, impact, monitoring expectations and rollback approach before making changes.

## Revision checklist

- [ ] Explain the difference between `/` and `/root`.
- [ ] Explain `pwd`, `ls -la`, `df -h` and `free -h`.
- [ ] Create a directory tree with `mkdir -p`.
- [ ] Explain `cp` versus `mv`.
- [ ] Decode permissions `644` and `744`.
- [ ] Explain `bash script.sh` versus direct execution.


## 9. Service logs and historical investigation with systemd journal

The systemd journal collects log records from system services and system components. Use `journalctl` to query those records.

### Commands practised

```bash
journalctl -u cron -n 20 --no-pager
journalctl -u cron --since today --no-pager
journalctl -u cron -f
journalctl -u cron -p err --no-pager
journalctl -u cron -p warning --no-pager
journalctl --list-boots
journalctl -u cron -b -1 --no-pager
```

| Option | Meaning |
|---|---|
| `-u cron` | Filter entries for the systemd unit named `cron`. |
| `-n 20` | Show the latest 20 entries. |
| `--no-pager` | Print directly instead of opening an interactive pager. |
| `--since today` | Include entries from the start of today. |
| `-f` | Follow the journal and wait for new entries; press Ctrl+C to stop following. |
| `-p err` | Show error priority and more severe priorities. |
| `-p warning` | Show warning priority and more severe priorities. |
| `--list-boots` | List boot sessions retained in the journal. |
| `-b -1` | Select the previous boot session; `-b 0` selects the current boot. |

Short options use one hyphen (for example, `-u`); long options conventionally use two (for example, `--no-pager`). Option meanings are command-specific. Consult `man journalctl` or `journalctl --help` for documentation.

### Log entry interpretation

Observed Cron journal entries showed:
- A service startup record from systemd.
- Cron informational messages, including processing `@reboot` jobs.
- Cron job execution records such as `(shakir) CMD (/bin/date ...)`.
- PAM session-opened and session-closed records around scheduled execution.
- A crontab reload record after the user's crontab was edited.

A record such as `cron[177]` identifies the process name and PID. A record such as `systemd[1]` identifies systemd (PID 1).

### Priority levels

From less severe to more severe:

`debug`, `info`, `notice`, `warning`, `err`, `crit`, `alert`, `emerg`.

Priority filtering is inclusive: `-p warning` includes warning and more severe entries, not warnings alone. The lab returned no Cron entries for `-p err`, but did show a repeated startup warning for an unset `EXTRA_OPTS` environment variable.

### Boot history investigation

The lab's `journalctl --list-boots` showed three retained sessions indexed `-2`, `-1`, and `0`. The previous-boot query `journalctl -u cron -b -1 --no-pager` showed Cron starting, reporting the unset `EXTRA_OPTS` warning, initialising, and then being cleanly stopped.

The logs established that the service deactivated successfully. They did not establish why it was stopped, so no cause was inferred. The repeated `EXTRA_OPTS` warning was noted but not pursued because it was non-blocking for the learning objective.

### Operational interpretation

- `systemctl` manages and inspects services; `journalctl` reads their journal records.
- A service can be active while its process is sleeping between scheduled tasks.
- No matching journal entries means no matching records were found in the available journal/time scope; it does not prove an event never occurred.
- Historical logs help reconstruct events, but conclusions must stay within the evidence.
- WSL boot sessions are WSL/Linux environment sessions and should not automatically be equated with full physical-host power cycles.

## 10. Process inspection and monitoring

Processes are running instances of programs. Linux assigns each process a process ID (PID). The parent process ID (PPID) identifies its parent process.

### Commands practised

```bash
ps
ps -ef
ps -p 177 -o pid,ppid,user,cmd
top
pgrep -af sleep
```

| Command | Purpose |
|---|---|
| `ps` | Snapshot of processes associated with the current terminal. |
| `ps -ef` | Full-format listing of processes across the system. |
| `ps -p 177 -o pid,ppid,user,cmd` | Inspect a selected PID and chosen columns. |
| `top` | Live, periodically refreshed process and resource monitor. |
| `pgrep -af sleep` | Find processes matching the full command line and display their command lines. |

The pipe and grep pattern `ps -ef | grep sleep` was also practised. The grep command can appear in its own results because its command line contains the search term. `pgrep` searches the process table directly.

### Process listing columns

For `ps -ef`:
- `UID`: process owner.
- `PID`: process ID.
- `PPID`: parent process ID.
- `C`: CPU utilisation indicator in this format.
- `STIME`: process start time.
- `TTY`: controlling terminal, if any.
- `TIME`: accumulated CPU time.
- `CMD`: command and arguments.

For `top`, the state column is labelled `S`:
- `R`: running or runnable.
- `S`: interruptible sleep.
- `D`: uninterruptible sleep, commonly waiting for I/O.
- `T`: stopped or job-control suspended.
- `Z`: zombie (exited, but not yet reaped by its parent).

A service process in `S` state is not necessarily stopped or unhealthy. Cron can be active while sleeping and waiting for scheduled work.

### Lab observations

- `ps` initially showed the Bash shell and the `ps` command itself.
- `ps -ef` showed systemd as PID 1 and Cron as PID 177 with PPID 1 and owner root.
- The user's Bash process was owned by `shakir`; a `ps` command launched from that shell appeared as its child.
- `ps -p 177 -o pid,ppid,user,cmd` confirmed Cron PID 177, PPID 1, owner root.
- `top` showed 23 tasks in one snapshot (1 running, 22 sleeping, 0 stopped, 0 zombie); a later snapshot showed 26 tasks (1 running, 25 sleeping, 0 stopped, 0 zombie). These are time-specific observations, not fixed system properties.
- The idle snapshot showed 100% CPU idle, about 7.8 GiB total memory, and no swap use.
- Running `yes > /dev/null` in a controlled lab produced a high CPU load (approximately 100% on the observed CPU view); Ctrl+C stopped the foreground workload and it disappeared from `top`.

### Interpreting top

The summary includes uptime, load averages (1, 5 and 15 minutes), task states, CPU time categories, RAM and swap. Load average is the average number of runnable tasks plus tasks in uninterruptible sleep; interpret it relative to available CPU capacity.

Important CPU fields:
- `us`: user-space CPU time.
- `sy`: kernel/system CPU time.
- `ni`: time spent on niced user processes.
- `id`: idle time.
- `wa`: I/O wait.
- `hi` and `si`: hardware and software interrupt time.
- `st`: time stolen by the hypervisor.

Memory fields include total, free, used, buff/cache and available. Linux uses otherwise idle memory for cache; `available` is generally more useful than `free` when assessing whether applications can allocate more memory. Swap is disk-backed virtual memory; zero swap use in this lab snapshot was normal.

In the process table, `VIRT` is virtual memory, `RES` is resident memory, `SHR` is shared memory, `PR` is scheduling priority, `NI` is nice value, `%CPU` and `%MEM` are resource percentages, and `TIME+` is accumulated CPU time.

### Process signals and controlled termination

A signal is a notification sent to a process. The `kill` command sends a signal to a PID; despite its name, it does not always send a force-kill signal.

| Signal | Number | Behaviour |
|---|---:|---|
| SIGINT | 2 | Interrupt request; Ctrl+C normally sends this to the foreground process group. |
| SIGKILL | 9 | Kernel-enforced termination; cannot be caught, blocked or handled by the target process. |
| SIGTERM | 15 | Graceful termination request; the process may handle it and perform cleanup. |

Lab commands:

```bash
sleep 600
pgrep -af sleep
kill -15 <PID>
pgrep -af sleep

sleep 600
pgrep -af sleep
kill -9 <PID>
pgrep -af sleep
```

In the successful SIGTERM exercise, the lab process was PID 12199. After `kill -15 12199`, `pgrep -af sleep` returned no match. In the SIGKILL exercise, the test process was PID 12204; after `kill -9 12204`, the search returned no match.

An earlier attempt to signal PID 12191 returned “No such process”; the subsequent `ps -p 12191` showed no process. The process had already exited, so that attempt did not demonstrate that SIGTERM caused its termination.

**Operational safety:** Identify and verify the exact target before signalling it. Prefer SIGTERM and validate the outcome. Use SIGKILL only when justified because it prevents application-level cleanup. Even SIGKILL may not immediately remove a process stuck in uninterruptible kernel sleep. Do not experiment on essential system services.

### Ownership and permissions (next section in progress)

Each process runs under a user identity. The lab showed Cron owned by root and the interactive Bash shell owned by `shakir`. Normally, a user can signal processes they own; root or an appropriately authorised privilege mechanism is needed to signal processes owned by other users, subject to additional security controls.

The next exercise is to inspect ownership and parentage with:

```bash
ps -p 1,177,315 -o pid,ppid,user,cmd
```

This command has been introduced but the exercise has not yet been completed.

## Progress checklist

- [x] Read service logs with `journalctl`.
- [x] Filter logs by unit, count, time and priority.
- [x] Follow logs live and exit with Ctrl+C.
- [x] Inspect boot history and previous-boot service logs.
- [x] Understand `ps`, PID, PPID and process ownership fields.
- [x] Monitor CPU, memory, load and process states with `top`.
- [x] Create and observe a controlled CPU workload.
- [x] Find a process with `pgrep`.
- [x] Practise SIGTERM and SIGKILL on temporary `sleep` processes.
- [ ] Complete process ownership and permissions investigation.
- [ ] Learn process priority, job control and further troubleshooting.

