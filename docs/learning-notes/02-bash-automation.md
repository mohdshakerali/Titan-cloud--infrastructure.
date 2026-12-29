# Bash Scripting and Automation

> Project TITAN — Cloud Infrastructure Engineering  
> Lab: Ubuntu 24.04.5 LTS on WSL 2. Current topics: variables, command substitution, exit codes, conditionals, disk monitoring and logging.

## 1. Variables

A variable stores a value for reuse.

```bash
SERVER_NAME="TITAN-LINUX-01"
ENVIRONMENT="Development"
OS="Ubuntu 24.04"

echo "$SERVER_NAME"
echo "$ENVIRONMENT"
echo "$OS"
```

Rules:
- Do not put spaces around assignment `=`.
- Use `$VARIABLE_NAME` to expand a value.
- Variable names are case-sensitive.
- Quote expansions such as `"$SERVER_NAME"` as a safe default; this prevents unintended word splitting and pathname expansion.

## 2. Command substitution

Command substitution runs a command and captures its standard output.

```bash
SERVER_NAME=$(hostname)
CURRENT_USER=$(whoami)
CURRENT_DATE=$(date)
OS_NAME=$(grep PRETTY_NAME /etc/os-release | cut -d '"' -f 2)
```

Explanation:
- `$(...)` runs the command inside parentheses and substitutes its output.
- `hostname` prints the hostname; `whoami` prints the current username; `date` prints date and time.
- `grep PRETTY_NAME /etc/os-release` selects the matching OS description line.
- `|` is a pipe: it sends standard output from one command to the next.
- `cut -d '"' -f 2` uses a double quote as delimiter and prints field 2.

Example `server_info.sh`:

```bash
#!/bin/bash

SERVER_NAME=$(hostname)
CURRENT_USER=$(whoami)
CURRENT_DATE=$(date)
OS_NAME=$(grep PRETTY_NAME /etc/os-release | cut -d '"' -f 2)

echo "===== TITAN SERVER INFORMATION ====="
echo "Hostname: $SERVER_NAME"
echo "Current User: $CURRENT_USER"
echo "Date: $CURRENT_DATE"
echo "Operating System: $OS_NAME"
echo "===================================="
```

## 3. Exit codes

A command returns an exit status when it finishes.

- `0` conventionally means success.
- Non-zero indicates failure or another command-defined outcome.
- Bash variable `$?` contains the status of the most recently completed foreground command or pipeline.

```bash
pwd
echo $?

ls /this_directory_does_not_exist
echo $?
```

Check `$?` immediately. Running another command first replaces the value. A particular non-zero code's meaning depends on the command; consult its documentation.

## 4. if/else

Conditionals select which commands run based on a test.

```bash
DISK_USAGE=65

if [ "$DISK_USAGE" -lt 70 ]; then
    echo "STATUS: Healthy"
else
    echo "STATUS: High"
fi
```

Syntax:
- `if` begins the conditional.
- `[ ... ]` is the shell test command. Spaces inside the brackets are required.
- `"$DISK_USAGE"` expands the variable and quotes its value.
- `-lt` means integer less than.
- `then` begins the true branch.
- `else` begins the alternative branch.
- `fi` closes the conditional (`if` backwards).

Integer operators:

| Operator | Meaning |
|---|---|
| `-eq` | equal |
| `-ne` | not equal |
| `-gt` | greater than |
| `-lt` | less than |
| `-ge` | greater than or equal |
| `-le` | less than or equal |

## 5. elif

`elif` means “else if”. Bash evaluates conditions from top to bottom and executes the first matching branch.

```bash
DISK_USAGE=75

if [ "$DISK_USAGE" -lt 70 ]; then
    echo "STATUS: Healthy"
elif [ "$DISK_USAGE" -lt 85 ]; then
    echo "STATUS: Warning"
else
    echo "STATUS: Critical"
fi
```

Illustrative lab thresholds:

| Usage | Status |
|---|---|
| Below 70% | Healthy |
| 70% to below 85% | Warning |
| 85% or higher | Critical |

These are teaching thresholds, not universal production standards. Real thresholds depend on workload, capacity planning and organisational policy.

## 6. Collect actual disk usage

Command:

```bash
df -h / | awk 'NR==2 {print $5}' | tr -d '%'
```

Breakdown:
1. `df -h /` reports usage for the filesystem containing `/`, in human-readable units.
2. `|` passes standard output to the next command.
3. `awk 'NR==2 {print $5}'` processes the output:
   - `awk` is a text-processing tool.
   - `NR` is the current input record number (normally line number).
   - `NR==2` selects the second line.
   - `{print $5}` prints the fifth whitespace-separated field (Use% in the expected output).
4. `tr -d '%'` deletes the percent sign.

The result is a value such as `1`, rather than `1%`, for integer comparison.

**Limitation:** Selecting line 2 depends on the expected `df` output layout. It is not a universal parser. Production scripts should parse robustly and validate that the result is numeric before comparing it.

## 7. Disk monitoring script

File: `~/titan/scripts/real_disk_monitor.sh`

```bash
#!/bin/bash

DISK_USAGE=$(df -h / | awk 'NR==2 {print $5}' | tr -d '%')

echo "================================"
echo "TITAN DISK MONITORING"
echo "================================"

echo "Current disk usage: $DISK_USAGE%"

if [ "$DISK_USAGE" -lt 70 ]; then
    echo "STATUS: Healthy"
elif [ "$DISK_USAGE" -lt 85 ]; then
    echo "STATUS: Warning"
else
    echo "STATUS: Critical"
fi

echo "================================"
```

Observed WSL lab output showed root filesystem usage around 1%, classified as Healthy. This monitors the WSL root filesystem, not a separate physical or production server.

## 8. Logging and output redirection

Logs preserve operational history and help troubleshooting.

| Operator | Meaning |
|---|---|
| `>` | Redirect standard output to a file, replacing previous contents. |
| `>>` | Append standard output, preserving previous contents. |
| `|` | Pass standard output to another command. |

```bash
echo "TITAN monitoring started" > ~/titan/logs/server_health.log
echo "Disk usage: 1% - Healthy" >> ~/titan/logs/server_health.log
echo "Memory status: Normal" >> ~/titan/logs/server_health.log

cat ~/titan/logs/server_health.log
```

The first command creates or overwrites the file. Later commands append. `cat` displays the file.

## 9. Timestamps

```bash
date '+%Y-%m-%d %H:%M:%S'
```

| Token | Meaning |
|---|---|
| `%Y` | Four-digit year |
| `%m` | Month (01–12) |
| `%d` | Day of month |
| `%H` | Hour (00–23) |
| `%M` | Minute |
| `%S` | Second |

Append a timestamped record:

```bash
echo "$(date '+%Y-%m-%d %H:%M:%S') | Disk usage: 1% | Healthy" >> ~/titan/logs/server_health.log
```

`$(date ...)` inserts the timestamp into the message before appending it. The lab displayed UTC; consistent timezone handling matters when correlating events across systems.

## 10. Disk monitoring with logging

Final lab version of `real_disk_monitor.sh`:

```bash
#!/bin/bash

# Define log file
LOG_FILE="$HOME/titan/logs/server_health.log"

# Collect actual disk usage
DISK_USAGE=$(df -h / | awk 'NR==2 {print $5}' | tr -d '%')

# Determine disk health
if [ "$DISK_USAGE" -lt 70 ]; then
    STATUS="Healthy"
elif [ "$DISK_USAGE" -lt 85 ]; then
    STATUS="Warning"
else
    STATUS="Critical"
fi

# Generate timestamp
TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')

# Generate monitoring message
MESSAGE="$TIMESTAMP | Disk usage: ${DISK_USAGE}% | Status: $STATUS"

# Display result
echo "$MESSAGE"

# Save result to log file
echo "$MESSAGE" >> "$LOG_FILE"
```

Observed successful output:

```text
2026-12-28 15:08:39 | Disk usage: 1% | Status: Healthy
```

The log retained earlier entries and appended the new timestamped record.

### What the script does

1. Defines the log file path under the user's home directory.
2. Collects disk usage from the root filesystem.
3. Compares the value against the lab thresholds.
4. Sets a status string.
5. Generates a timestamp.
6. Builds one message.
7. Prints the message and appends it to the log.

### Production considerations

This is a learning script, not yet production-hardened. Before operational use:
- Validate command output and handle collection failures.
- Avoid relying on a fragile fixed output line from `df`.
- Check that the log directory exists and writing succeeds.
- Capture useful error output and return appropriate exit statuses.
- Set thresholds based on workload and filesystem.
- Add log rotation/retention so logs do not grow indefinitely.
- Do not treat WSL filesystem usage as representative of a production host.

## Progress

- [x] Variables and variable expansion.
- [x] Command substitution.
- [x] Exit codes and `$?`.
- [x] if/else.
- [x] elif and threshold-based status.
- [x] Pipes and text extraction with `awk` and `tr`.
- [x] Disk usage monitoring.
- [x] Output redirection and append logging.
- [x] Timestamped log entries.
- [x] Combined monitoring and logging script.

Next planned lesson: **Bash functions** — reusable command blocks, function calls, parameters, and return status versus printed output. Then continue to loops and scheduling, explaining each concept before exercises.


## 11. Bash functions and parameters

A function is a named, reusable block of shell commands. Defining a function does not execute its body; calling its name does.

```bash
greet() {
    echo "Welcome to Project TITAN"
}

greet
```

The function name is `greet`. The commands between `{` and `}` form its body. The final `greet` line calls it.

### Reusable server information functions

```bash
show_server_info() {
    echo "=========================="
    echo "TITAN SERVER INFORMATION"
    echo "=========================="
    hostname
    whoami
    uptime
}

show_disk_info() {
    echo "========================="
    echo "TITAN DISK INFORMATION"
    echo "========================="
    df -h /
}

show_server_info
show_disk_info
```

### Function positional parameters

Arguments supplied when calling a function are available through positional parameters:

```bash
show_server_info() {
    SERVER_NAME="$1"
    ENVIRONMENT="$2"
    echo "Server Name: $SERVER_NAME"
    echo "Environment: $ENVIRONMENT"
}

show_server_info "TITAN-LINUX-01" "Development"
show_server_info "TITAN-LINUX-02" "Production"
```

- `$1` is the first argument supplied to the function.
- `$2` is the second argument.
- `SERVER_NAME="$1"` assigns the first argument's value to a named variable.
- `ENVIRONMENT="$2"` assigns the second argument's value.
- Quoting values protects spaces and special characters from unintended shell word splitting and pathname expansion.

### Function exit status

Bash functions can return an exit status with `return`. The status is conventionally 0 for success and non-zero for failure or another condition. Unlike a Python function return, Bash's `return` status is an integer exit status, not an arbitrary text value.

```bash
check_server() {
    echo "Checking server..."
    return 1
}

check_server
echo "$?"
```

The function's status is available in `$?` immediately after the function call. Any subsequent command changes `$?`.

A service-check example used during the lesson:

```bash
check_cron() {
    echo "Checking Cron service..."
    if systemctl is-active --quiet cron; then
        echo "Cron service is running."
        return 0
    else
        echo "Cron service is not running."
        return 1
    fi
}

check_cron
echo "Function exit status: $?"
```

- `systemctl` is the systemd service manager command.
- `is-active` checks whether the named unit is active.
- `--quiet` suppresses normal status text; the command's exit status can be tested.
- `return 0` and `return 1` communicate success/failure to the caller.

The lab confirmed systemd was PID 1 and the Cron service was active. The service status output also showed that Cron was enabled, meaning configured to start automatically, which is distinct from whether it is active right now.

## 12. Cron scheduling

Cron is a time-based job scheduler. The Cron daemon checks scheduled entries and launches commands when their schedule matches. A crontab is a user's scheduled-job table.

Useful distinction:
- Cron schedules and launches tasks.
- systemd/systemctl manages services.
- journalctl reads systemd journal logs.

### Inspect and edit a user's crontab

```bash
crontab -l
crontab -e
```

- `crontab -l` lists the current user's scheduled jobs.
- `crontab -e` opens the current user's crontab for editing.
- “no crontab for shakir” means that user has no personal crontab entries; it does not mean the Cron service is absent.

### Five-field schedule format

```text
minute hour day-of-month month day-of-week command
```

Example:

```text
0 2 * * * /path/to/script
```

This schedules the command at 02:00 every day. The five schedule fields specify minute, hour, day of month, month and day of week. An asterisk means every allowed value for that field.

### Controlled one-minute test

A temporary test entry was added:

```bash
* * * * * /bin/date >> /home/shakir/titan/logs/cron_test.log 2>&1
```

Interpretation:
- Five asterisks schedule the command every minute.
- `/bin/date` prints a timestamp.
- `>>` appends standard output to the log file.
- `2>&1` redirects standard error (file descriptor 2) to the same destination as standard output (file descriptor 1).

Linux standard file descriptors:
- `0`: standard input.
- `1`: standard output.
- `2`: standard error.

The ampersand in `2>&1` indicates that `1` is a file descriptor, not a filename. Redirections are processed left to right. For example, `command > output.log 2>&1` sends both output streams to the file. The order can change the result.

The lab verified repeated timestamp entries in `~/titan/logs/cron_test.log` and matching journal records showing Cron launching the command. The temporary crontab entry was then removed and `crontab -l` confirmed no active personal test entry remained. The log file was retained as lab evidence.

### Cron operational notes

- Cron commands run with a limited environment; use absolute paths for commands and files where practical.
- Verify permissions and the execution account.
- Redirect output deliberately and inspect logs.
- Consider timezone and daylight-saving behaviour for scheduled jobs.
- Avoid leaving temporary test jobs installed.
- Test scripts manually before scheduling them.
- A Cron service can be active while its process is sleeping between scheduled work.

## Progress checklist

- [x] Variables and command substitution.
- [x] Exit codes and conditional logic.
- [x] Disk monitoring with text extraction.
- [x] Logging and timestamps.
- [x] Reusable functions.
- [x] Function positional parameters.
- [x] Function exit status and service check.
- [x] Cron schedule syntax and a controlled scheduled-job test.
- [x] Verify Cron execution in journal logs and remove the temporary job.

Next Bash topics: loops, input validation, robust error handling, logging improvements and production-minded script structure.
