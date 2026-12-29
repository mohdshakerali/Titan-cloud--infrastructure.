# Cron Job Scheduling and Automation

> Project TITAN — Cloud Infrastructure Engineering  
> Lab: Ubuntu 24.04.5 LTS on WSL 2  
> Status: Practical scheduling test completed and removed

## Objective

Understand Cron, inspect a user's crontab, schedule a harmless recurring command, verify execution and remove the temporary test job.

## 1. What is Cron?

Cron is a time-based job scheduler on Unix-like systems. The Cron daemon checks scheduled entries and launches commands when their schedule matches.

A **crontab** is a table of scheduled commands. Each user can have their own crontab.

Examples of operational tasks commonly scheduled with Cron:
- Periodic health checks.
- Log cleanup or rotation support tasks.
- Backup scripts.
- Report generation.
- Data or maintenance jobs.

Cron schedules tasks; systemd/systemctl manages services. These tools have related but different responsibilities.

## 2. Check the service and current user's jobs

```bash
systemctl status cron
crontab -l
```

- `systemctl status cron` shows the service's current state and recent status information.
- `crontab -l` lists the current user's scheduled jobs.
- A message such as `no crontab for shakir` means the user has no personal crontab entries. It does not mean the Cron service is missing.

The lab confirmed the Cron service was active. Its status also showed it was enabled. **Active** means running now; **enabled** means configured to start automatically through the service manager.

## 3. Cron schedule syntax

A standard user crontab entry has five schedule fields followed by the command:

```text
minute hour day-of-month month day-of-week command
```

Example:

```text
0 2 * * * /path/to/script
```

This runs the command at 02:00 every day.

- Minute: 0–59.
- Hour: 0–23.
- Day of month: 1–31.
- Month: 1–12 (names may also be supported).
- Day of week: 0–7 depending on implementation (Sunday is commonly 0 or 7).
- `*` means every permitted value for that field.

## 4. Edit the user's crontab

```bash
crontab -e
```

This opens the current user's crontab in the configured editor. Save the file to install changes. Use `crontab -l` afterwards to verify the installed entries.

## 5. Controlled one-minute test

A harmless test entry was added:

```bash
* * * * * /bin/date >> /home/shakir/titan/logs/cron_test.log 2>&1
```

Interpretation:
- The five asterisks mean every minute, every hour, every day of the month, every month and every day of the week.
- `/bin/date` prints the current date and time.
- `>>` appends standard output to the file instead of overwriting it.
- `2>&1` redirects standard error to the same destination as standard output.

### File descriptors and redirection

Linux conventionally uses:
- `0`: standard input (stdin).
- `1`: standard output (stdout).
- `2`: standard error (stderr).

In `2>&1`, the ampersand means that `1` refers to an existing file descriptor, not a file literally named `1`.

Redirections are processed from left to right. For example:

```bash
command > output.log 2>&1
```

First stdout is redirected to the file, then stderr is redirected to the same destination as stdout.

The order matters. `command 2>&1 > output.log` first points stderr to the original stdout destination, then redirects stdout to the file. The two forms are not equivalent.

## 6. Verify the scheduled execution

The test log was inspected with:

```bash
cat ~/titan/logs/cron_test.log
```

It contained timestamp lines at approximately one-minute intervals, confirming the command was launched repeatedly.

The system journal was also inspected:

```bash
journalctl -u cron -n 20 --no-pager
```

Entries showed the user session being opened and closed and Cron launching the configured `/bin/date` command. This provided independent evidence that the scheduler executed the entry.

## 7. Remove the temporary job

The test entry was removed using:

```bash
crontab -e
crontab -l
```

After saving the edited crontab, `crontab -l` showed no active personal test entry (only the explanatory comments). The test log was retained as lab evidence.

## 8. Operational considerations

- Use absolute paths for commands and files because Cron runs with a limited environment.
- Confirm the account under which a job runs.
- Check script permissions and dependencies.
- Redirect output deliberately and inspect logs.
- Consider the host timezone and daylight-saving changes.
- Avoid leaving temporary test entries behind.
- Test a script manually before scheduling it.
- Monitor whether scheduled tasks complete successfully, not merely whether Cron is active.

## Key takeaways

- Cron is a scheduler, not a service manager.
- A crontab defines when commands run.
- The five schedule fields determine execution timing.
- `>>` appends output; `2>&1` combines stderr with stdout's current destination.
- Verify jobs through both their output and service logs.
- Remove temporary jobs after testing.

## Progress

- [x] Explain Cron and crontab.
- [x] Check Cron service status.
- [x] Inspect a user's crontab.
- [x] Explain the five schedule fields.
- [x] Install a one-minute test entry.
- [x] Verify timestamp output.
- [x] Verify execution in the journal.
- [x] Remove the temporary job.
