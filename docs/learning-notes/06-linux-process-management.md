# Linux Process Management and Signals

> Project TITAN — Cloud Infrastructure Engineering  
> Lab: Ubuntu 24.04.5 LTS on WSL 2  
> Status: Process inspection, monitoring and controlled termination completed; ownership exercise pending

## Objective

Inspect processes, understand PID and PPID, monitor resource usage, interpret process states, and safely terminate controlled test processes.

## 1. What is a process?

A process is a running instance of a program. The Linux kernel assigns each process a process ID (PID). A process usually has a parent process ID (PPID), identifying the process that created it.

## 2. Process inspection with ps

```bash
ps
ps -ef
ps -p 177 -o pid,ppid,user,cmd
```

- `ps` shows a snapshot of processes associated with the current terminal.
- `-e` selects processes across the system.
- `-f` requests full-format output.
- `-p` selects one or more PIDs.
- `-o` chooses output columns.

Common `ps -ef` columns:
- UID: process owner.
- PID: process ID.
- PPID: parent process ID.
- C: CPU utilisation indicator in this output format.
- STIME: process start time.
- TTY: controlling terminal, if any.
- TIME: accumulated CPU time.
- CMD: command and arguments.

The lab showed systemd as PID 1 and Cron as PID 177, owned by root with PPID 1. The interactive Bash process was owned by shakir.

## 3. Search for processes

```bash
ps -ef | grep sleep
pgrep -af sleep
```

- `ps -ef` lists processes.
- `|` passes stdout from the left command to the right command.
- `grep sleep` keeps lines containing the search text.
- The grep command may appear in its own results because its command line contains the search term.
- `pgrep` searches the process table directly.
- `-f` matches against the full command line.
- `-a` displays the full command line along with the PID.

The lab used `pgrep -af sleep` to identify temporary `sleep 600` processes.

## 4. Live monitoring with top

```bash
top
```

`top` refreshes process and resource information periodically. Press `q` to quit.

### Summary information

- Uptime: time since the Linux environment started.
- Load averages: average load over 1, 5 and 15 minutes. Load includes runnable tasks and tasks in uninterruptible sleep; interpret it relative to CPU capacity.
- Tasks: counts of running, sleeping, stopped and zombie processes.
- CPU: user, system, nice, idle, I/O wait, hardware interrupt, software interrupt and stolen time.
- Memory: total, free, used, buff/cache and available.
- Swap: total and used swap.

`available` memory is generally more useful than `free` when assessing memory available for new allocations, because Linux uses otherwise idle RAM for cache.

### Process table fields

- PID: process ID.
- USER: process owner.
- PR: scheduling priority.
- NI: nice value.
- VIRT: virtual memory size.
- RES: resident physical memory.
- SHR: shared memory.
- S: process state.
- %CPU and %MEM: CPU and memory percentages.
- TIME+: accumulated CPU time.
- COMMAND: process name/command.

### Process states

| State | Meaning |
|---|---|
| R | Running or runnable. |
| S | Interruptible sleep; waiting for an event. |
| D | Uninterruptible sleep, commonly waiting for I/O. |
| T | Stopped or job-control suspended. |
| Z | Zombie: exited but not yet reaped by its parent. |

A service process in S state is not necessarily unhealthy. Cron can be active while sleeping and waiting for scheduled work.

### Lab observations

- An idle snapshot showed most CPU time as idle and most processes sleeping.
- A controlled `yes > /dev/null` workload produced high CPU usage. Ctrl+C interrupted the foreground process and it disappeared from `top`.
- These observations describe the WSL lab at those moments; they are not fixed resource limits or production baselines.

## 5. Signals and process termination

A signal is a notification sent to a process. The `kill` command sends a signal to a PID; its name does not mean it always sends a force-kill signal.

| Signal | Number | Meaning |
|---|---:|---|
| SIGINT | 2 | Interrupt request; Ctrl+C normally sends it to the foreground process group. |
| SIGKILL | 9 | Forceful kernel termination; cannot be caught, blocked or handled by the target. |
| SIGTERM | 15 | Graceful termination request; the process may handle it and clean up. |

### Controlled SIGTERM exercise

Start a harmless process in terminal 1:

```bash
sleep 600
```

In terminal 2, identify it:

```bash
pgrep -af sleep
```

Then send SIGTERM using the actual PID returned:

```bash
kill -15 <PID>
pgrep -af sleep
```

The lab successfully terminated test PID 12199 using SIGTERM; the subsequent process search returned no match.

An earlier attempt to signal PID 12191 returned “No such process”; the process had already exited. The later check showed it was absent, so that attempt did not demonstrate successful SIGTERM delivery.

### Controlled SIGKILL exercise

A separate `sleep 600` process was identified as PID 12204 and terminated with:

```bash
kill -9 12204
pgrep -af sleep
```

The subsequent search returned no match.

### Operational safety

1. Identify the process.
2. Verify the PID, owner and command.
3. Prefer SIGTERM and allow the application to clean up.
4. Validate whether the process exited.
5. Use SIGKILL only when justified.

SIGKILL prevents application-level cleanup. A process in uninterruptible D state may not disappear until its kernel wait completes. Never practise termination against essential system processes.

## 6. Process ownership (next practical exercise)

Each process runs under a user identity. The lab showed Cron owned by root and the interactive Bash shell owned by shakir.

Generally, users can signal processes they own. Root or an authorised privilege mechanism is normally required to signal another user's process, subject to other security controls.

Next inspection command:

```bash
ps -p 1,177,315 -o pid,ppid,user,cmd
```

The ownership comparison has been introduced but the exercise is not yet marked complete.

## Key takeaways

- Use ps for a process snapshot and top for live monitoring.
- PID identifies a process; PPID identifies its parent.
- pgrep searches for processes by name or command line.
- Process state S means sleeping, not necessarily stopped.
- SIGTERM requests graceful termination; SIGKILL forces termination.
- Verify the exact process before sending a signal.

## Progress

- [x] Inspect current-terminal processes with ps.
- [x] List all processes with ps -ef.
- [x] Inspect selected PID fields.
- [x] Search processes with grep and pgrep.
- [x] Monitor system resources with top.
- [x] Observe a controlled CPU workload.
- [x] Explain R, S, D, T and Z process states.
- [x] Terminate a temporary process with SIGTERM.
- [x] Terminate a temporary process with SIGKILL.
- [ ] Complete process ownership and permissions investigation.
