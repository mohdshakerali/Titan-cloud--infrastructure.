# Bash Functions, Parameters and Return Status

> Project TITAN — Cloud Infrastructure Engineering  
> Lab: Ubuntu 24.04.5 LTS on WSL 2  
> Status: Practical lesson completed

## Objective

Create reusable Bash functions, pass information into them, and use function exit status to communicate success or failure to the calling script.

## 1. What is a function?

A function is a named, reusable block of commands. It helps avoid repeating the same command sequence in multiple places.

```bash
greet() {
    echo "Welcome to Project TITAN"
}

greet
```

- `greet()` defines a function named greet.
- The commands inside braces form the function body.
- Defining the function does not run it.
- The final `greet` line calls (executes) the function.

## 2. Multiple functions in one script

Lab file: `~/titan/scripts/function_demo.sh`

```bash
#!/bin/bash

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

The script defines two functions and calls each one. This separates server information from disk information and makes the script easier to maintain.

## 3. Function parameters

A function can receive arguments when it is called.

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

For the first call:
- `$1` contains `TITAN-LINUX-01`.
- `$2` contains `Development`.

For the second call, those positional parameters contain the second call's arguments.

`SERVER_NAME="$1"` assigns the first argument's value to a descriptive variable. `ENVIRONMENT="$2"` assigns the second. Quoting expansions is a safe default, especially when values may contain spaces.

## 4. Function return status

Bash functions communicate success or failure using an exit status.

```bash
check_server() {
    echo "Checking server..."
    return 1
}

check_server
echo "$?"
```

- `return 0` conventionally means success.
- A non-zero status indicates failure or another command-defined outcome.
- `$?` contains the status of the most recently completed command or function.
- Read `$?` immediately; another command overwrites it.

Unlike Python's `return`, Bash's `return` sets an integer status. To pass text/data from a Bash function, a common approach is to print it and capture standard output with command substitution.

## 5. Practical service-check example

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

- `systemctl` communicates with systemd, the service manager.
- `is-active` checks whether the named service unit is active.
- `--quiet` suppresses normal output; the command's exit status is still available to the conditional.
- `if` branches based on that status.

## 6. Common troubleshooting observation

The first version of the lab script had an accidental character before the shebang. The first line must begin exactly with `#!/bin/bash` for direct execution to select Bash correctly.

## Key takeaways

- A function is defined first and called separately.
- Functions make scripts reusable and easier to organise.
- `$1`, `$2`, etc. refer to arguments passed to a function.
- `return` sets a function's exit status; `$?` reads the most recent status.
- A service-check function can use `systemctl is-active --quiet` in an `if` condition.

## Progress

- [x] Define and call a function.
- [x] Create and call multiple functions.
- [x] Pass positional parameters.
- [x] Explain `$1` and `$2`.
- [x] Use `return 0` / `return 1`.
- [x] Check a service using systemctl from a function.
