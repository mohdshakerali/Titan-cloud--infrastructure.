# Linux Log Investigation with journalctl

> Project TITAN — Cloud Infrastructure Engineering  
> Lab: Ubuntu 24.04.5 LTS on WSL 2  
> Status: Core journal investigation exercises completed

## Objective

Use the systemd journal to inspect service events, filter by unit, time and priority, follow new entries, and review logs from previous boot sessions.

## 1. What is the systemd journal?

On a system using systemd, the journal collects log records from the system manager, services and other components. The `journalctl` command queries and displays those records.

This is useful when investigating:
- Why a service failed to start.
- Whether a service restarted.
- What a scheduled job launched.
- What happened before or after a system event.
- Whether an error or warning was recorded.

`systemctl` manages and inspects services. `journalctl` reads journal records.

## 2. Inspect recent logs for one service

```bash
journalctl -u cron -n 20 --no-pager
```

| Part | Meaning |
|---|---|
| `journalctl` | Query the systemd journal. |
| `-u cron` | Filter records for the Cron unit. |
| `-n 20` | Show the latest 20 matching entries. |
| `--no-pager` | Print directly rather than opening an interactive pager. |

A short option generally uses one hyphen (for example `-u`); a long option uses two (for example `--no-pager`). The exact meaning of each option is specific to the command.

## 3. Follow logs live

```bash
journalctl -u cron -f
```

The `-f` option follows the journal and waits for new entries, similar to following a growing log file. Press Ctrl+C to stop following. The command does not itself create new events; new records appear only when the service or system emits them.

## 4. Filter by priority

```bash
journalctl -u cron -p err --no-pager
journalctl -u cron -p warning --no-pager
```

Priority levels from less severe to more severe:

`debug`, `info`, `notice`, `warning`, `err`, `crit`, `alert`, `emerg`.

Priority filters are inclusive: `-p warning` shows warning and more severe entries. `-p err` shows error and more severe entries.

The lab returned no Cron entries for `-p err`. The warning filter showed a repeated startup warning:

```text
cron.service: Referenced but unset environment variable evaluates to an empty string: EXTRA_OPTS
```

The service still started and ran. The warning was documented as non-blocking for the exercise and deliberately not pursued further. A warning should not be assumed harmless in every environment; assess impact and evidence before deciding whether to investigate.

## 5. Inspect boot history

```bash
journalctl --list-boots
```

This lists boot sessions retained in the journal, with an index, boot ID, first entry and last entry.

Common boot selectors:
- `-b` or `-b 0`: current boot.
- `-b -1`: previous boot.
- `-b -2`: boot before the previous one, if retained.

Inspect Cron from the previous boot:

```bash
journalctl -u cron -b -1 --no-pager
```

The lab showed Cron starting, logging its startup information and warning, then being stopped and deactivated successfully. The logs established the sequence but did not establish why the service was stopped; no cause was inferred.

WSL boot sessions are Linux/WSL environment sessions and should not automatically be equated with a full physical-host power cycle.

## 6. Read log records carefully

Examples observed:
- `systemd[1]`: systemd process with PID 1.
- `cron[177]`: Cron process with PID 177.
- `(shakir) CMD (...)`: Cron launched the listed command for user shakir.
- `pam_unix(cron:session)`: PAM recorded a Cron session opening or closing.

A journal entry provides evidence about an event. It does not necessarily explain the underlying cause. Correlate timestamps, service status, application logs and other evidence before drawing conclusions.

## 7. Useful additional filters

```bash
journalctl --since today --no-pager
journalctl -u cron --since "30 minutes ago" --no-pager
journalctl -p warning --since today --no-pager
```

- `--since` limits records to a starting time.
- You can combine filters, such as unit and time.
- Always ensure the time range and timezone match the incident being investigated.

## Key takeaways

- Journalctl is the main command for querying the systemd journal.
- `-u` filters by service unit.
- `-n` limits the number of displayed records.
- `--no-pager` avoids an interactive pager.
- `-f` follows new entries.
- `-p` filters by priority, including more severe priorities.
- `--list-boots` and `-b -1` help inspect retained previous-boot logs.
- Absence of matching entries is not proof that an event never happened.

## Progress

- [x] Read recent Cron service logs.
- [x] Explain `-u`, `-n` and `--no-pager`.
- [x] Follow logs and stop with Ctrl+C.
- [x] Filter errors and warnings.
- [x] List retained boot sessions.
- [x] Inspect previous-boot Cron records.
- [x] Interpret service, Cron and PAM log entries.
