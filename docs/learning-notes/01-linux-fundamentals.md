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
