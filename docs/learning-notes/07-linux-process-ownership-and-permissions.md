# Linux Process Ownership and Permissions

> Project TITAN — Cloud Infrastructure Engineering  
> Lab environment: Ubuntu 24.04.5 LTS on WSL 2  
> Status: Core ownership, permissions, umask, directory permissions and SUID fundamentals covered. SGID and sticky-bit practical labs intentionally deferred.

## Objective

Understand how Linux identifies users and groups, how processes run under user identities, how filesystem permissions control access, and how to inspect and safely change ownership and permissions.

## 1. User and group identity

Linux associates users and processes with numeric user IDs (UIDs) and group IDs (GIDs). Names such as `shakir`, `root` and `appuser` are human-readable mappings to those numeric IDs.

Inspect the current identity:

```bash
id
` ```

The output includes:
- `uid`: the current user's UID and username.
- `gid`: the primary group ID and group name.
- `groups`: supplementary group memberships.

In this WSL lab, the interactive user was `shakir`, UID 1000, with primary GID 1000. The user belonged to groups including `sudo`.

Inspect account and group records:

```bash
getent passwd appuser
getent group appuser
getent group shakir
` ```

A user's primary group is recorded in the user's account entry. It may not appear in the explicit supplementary-member list shown by `getent group`.

## 2. Process identity

A process runs with user and group credentials. The real UID identifies the user who initiated the process; the effective UID is important for many permission checks.

Inspect PID 1:

```bash
ps -p 1 -o pid,ppid,user,cmd
` ```

Inspect the current Bash process:

```bash
ps -p $$ -o pid,ppid,user,cmd
` ```

- `-p` selects the process ID.
- `$$` is expanded by Bash to the current shell's PID.
- `-o` selects output columns.
- `PID`, `PPID`, `USER` and `CMD` show process ID, parent PID, owner and command.

The lab showed PID 1 running as root and the interactive Bash shell running as shakir.

## 3. Read Linux file permissions

Use:

```bash
ls -l /path/to/file
ls -ld /path/to/directory
` ```

Example:

```text
-rwxr-xr-- 1 appuser users 1200 Jan 2 10:00 example.sh
` ```

The first character indicates the object type (`-` regular file, `d` directory). The next nine characters are permission bits in three groups:

| Position | Applies to |
|---|---|
| First three | Owner/user (u) |
| Next three | Group (g) |
| Last three | Others (o) |

Permission meanings:
- `r`: read.
- `w`: write.
- `x`: execute for a file; search/traverse for a directory.
- `-`: permission not granted.

For the example, the owner has read/write/execute, the group has read/execute, and others have read only.

## 4. File and directory permission behaviour

For regular files:
- Read allows viewing file contents.
- Write allows modifying file contents.
- Execute allows running an executable file, subject to other requirements such as a valid interpreter for scripts.

For directories:
- Read allows listing directory entry names.
- Write allows creating, deleting or renaming entries, subject to directory search permission and other controls.
- Execute allows searching/traversing the directory and accessing entries by name.

A user generally needs execute permission on every parent directory in a path to reach a file below it. The `namei` command can help identify where traversal is blocked:

```bash
namei -l /home/shakir/titan/ownership-lab
` ```

In the lab, changing ownership of a directory under `/home/shakir` did not make it accessible to another account because that account lacked traversal permission on the parent `/home/shakir`. A separate application directory under `/opt` was used to demonstrate service-account access without opening the user's home directory.

## 5. Change permissions with chmod

### Symbolic mode

```bash
chmod u+x script.sh
chmod g-w file.txt
chmod g=rw file.txt
chmod o+x directory
` ```

- `chmod`: change mode/permissions.
- `u`, `g`, `o`: owner, group and others.
- `+`: add permission.
- `-`: remove permission.
- `=`: set the selected class to exactly the specified permissions.
- `r`, `w`, `x`: read, write and execute.

Examples:
- `chmod u+x script.sh` adds execute permission for the owner.
- `chmod g-w file.txt` removes group write permission.
- `chmod g=rw file.txt` sets group permissions to read and write, removing any other group permission not specified.
- `chmod o+x directory` adds directory traversal permission for others.

### Numeric mode

Permission values are:
- Read = 4
- Write = 2
- Execute = 1

Add the values for each class:
- 7 = rwx
- 6 = rw-
- 5 = r-x
- 4 = r--
- 0 = ---

Examples:

```bash
chmod 640 file.txt
chmod 755 directory
chmod 744 script.sh
` ```

| Mode | Owner | Group | Others |
|---|---|---|---|
| 640 | rw- | r-- | --- |
| 755 | rwx | r-x | r-x |
| 744 | rwx | r-- | r-- |

Use the least permissions required. A script normally needs execute permission for the users who should run it; it does not automatically need to be writable by everyone.

## 6. Change ownership with chown and chgrp

Change both owner and group:

```bash
sudo chown appuser:appuser /opt/titan-app
` ```

Change only the group:

```bash
sudo chgrp users /opt/titan-app/app-test.txt
` ```

Change ownership recursively:

```bash
sudo chown -R appuser:appuser /opt/titan-app
` ```

- `chown`: change file owner and optionally group.
- `chgrp`: change group ownership.
- `sudo`: run the command with authorised elevated privileges.
- `-R`: recurse through a directory tree.
- `owner:group`: specify both owner and group.

The lab created a system account and group named `appuser` using:

```bash
sudo adduser --system --group appuser
` ```

A service-style directory at `/opt/titan-app` was assigned to `appuser:appuser`. A process run as appuser could create a file there. A recursive ownership change was practised on this dedicated lab directory.

**Safety:** Always verify the target path before using `chown -R`. Recursive ownership changes on broad or incorrect paths can damage a system. Do not recursively change ownership of system directories such as `/usr`, `/etc` or `/`.

## 7. Execute a command as another user

The lab used:

```bash
sudo -u appuser touch /opt/titan-app/app-test.txt
sudo -u appuser /opt/titan-app/test-script.sh
` ```

- `sudo`: invoke a command with authorised privileges.
- `-u appuser`: run the specified command as appuser.
- `touch`: create an empty file or update timestamps.
- The second command runs the script with appuser's identity.

The test script printed a message and used `whoami` to show that it was running as appuser. This demonstrated that changing the execution identity is different from changing the ownership of the script itself.

## 8. Process ownership and signals

A user normally can signal processes they own. Signalling another user's process generally requires root or an authorised privilege mechanism.

The lab started harmless `sleep` processes under shakir and appuser, then inspected them:

```bash
ps -C sleep -o pid,user,uid,cmd
` ```

- `-C sleep`: select processes by command name.
- `-o`: select columns.
- `PID`: process ID.
- `USER`: username.
- `UID`: numeric user ID.
- `CMD`: command.

An attempt by shakir to terminate appuser's process was denied with “Operation not permitted”. The process was then terminated with authorised sudo:

```bash
sudo kill -15 <PID>
` ```

Replace `<PID>` with the verified process ID. Prefer SIGTERM (15) to request graceful termination. Verify the PID, owner and command before sending a signal; never guess a PID.

## 9. Umask and default permissions

The umask controls which permission bits are removed from the default permissions when new files and directories are created. It does not modify existing files.

Inspect it:

```bash
umask
` ```

The lab's umask was `0022`.

Typical base permissions used for creation:
- Regular files: `666` (rw-rw-rw-); execute is not granted by default.
- Directories: `777` (rwxrwxrwx).

The umask removes selected bits from those base modes; it is not ordinary decimal subtraction.

| Umask | New regular file | New directory |
|---|---|---|
| 0022 | 644 | 755 |
| 0002 | 664 | 775 |
| 0027 | 640 | 750 |

The leading zero is the special-permission digit. The remaining digits apply to owner, group and others. The user correctly calculated the expected directory mode for umask `0027` as `750`. The practical experiment changing the active umask was intentionally skipped.

## 10. Special permission: SUID

SUID (Set User ID) is a special permission bit most relevant to executable files. When an eligible SUID executable runs, its effective UID is set to the file owner's UID for the execution.

Inspect the system password utility:

```bash
ls -l /usr/bin/passwd
` ```

The lab output was:

```text
-rwsr-xr-x 1 root root 63640 Dec 16 18:32 /usr/bin/passwd
` ```

The `s` in the owner's execute position indicates SUID is enabled and the owner execute bit is set. Because the file owner is root, the program can perform the privileged operations it is designed to perform. The program still applies its own rules; SUID does not give the caller an unrestricted root shell.

Special permission numeric values:
- SUID = 4
- SGID = 2
- Sticky bit = 1

For example, `4755` combines SUID with ordinary mode `755`. This numeric example explains the notation; do not apply SUID casually to arbitrary executables.

A SUID inventory was viewed with:

```bash
find /usr/bin -perm -4000 -type f
` ```

- `find /usr/bin`: search below `/usr/bin`.
- `-perm -4000`: match files that have all permission bits specified by `4000` set; the leading hyphen means all specified bits must be present.
- `-type f`: restrict results to regular files.

The lab listed SUID executables including `mount`, `newgrp`, `fusermount3`, `sudo`, `gpasswd`, `passwd`, `umount`, `su`, `chfn` and `chsh`. Their presence is not by itself evidence of a vulnerability. SUID programs are security-sensitive because a flaw in a privileged executable can create a privilege-escalation risk.

## 11. SGID and sticky bit — deferred

The concepts were introduced but the practical exercises were intentionally skipped at the learner's request.

- SGID on an executable affects the effective group identity during execution.
- SGID on a directory commonly causes newly created entries to inherit the directory's group.
- The sticky bit on a shared writable directory restricts deletion or renaming of entries to the file owner, directory owner or a privileged user.

These topics can be revisited in a later security-focused lab.

## Key operational lessons

1. Linux permission checks use numeric identities and process credentials, not just visible usernames.
2. Directory execute permission means search/traversal, not running a program.
3. Access to a file can fail because a parent directory blocks traversal.
4. Ownership and mode bits solve different problems.
5. Umask affects permissions at creation time; chmod changes existing permissions.
6. Use dedicated service accounts and narrowly scoped directories for applications.
7. Treat SUID executables as security-sensitive and audit them deliberately.
8. Verify targets before using privileged or recursive commands.

## Progress

- [x] Inspect user and group identity with `id` and `getent`.
- [x] Inspect process identity with `ps`.
- [x] Read owner, group and permission fields with `ls -l`.
- [x] Practise symbolic and numeric `chmod`.
- [x] Practise `chown`, `chgrp` and recursive ownership on a lab directory.
- [x] Create and inspect a system service-style account.
- [x] Run commands as another user with `sudo -u`.
- [x] Understand process ownership and signal permission checks.
- [x] Understand umask and calculate default file/directory modes.
- [x] Inspect SUID on `passwd` and inventory SUID executables.
- [ ] Practise SGID directory group inheritance.
- [ ] Practise sticky-bit behaviour in a shared directory.
