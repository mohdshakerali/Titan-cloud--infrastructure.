# Python Functions

## Lesson objective

Learn how to define and reuse functions in Python, pass information into them using parameters and arguments, and return results. Functions help keep infrastructure automation code organised and reusable.

## 1. What is a function?

A function is a reusable block of code that performs a specific task.

A function is defined with the `def` keyword:

```python
def greet():
    print("Welcome to TITAN Infrastructure Automation")
```

Defining a function does not execute its body. Call it by writing its name followed by parentheses:

```python
def greet():
    print("Welcome to TITAN Infrastructure Automation")

greet()
```

Output:

```text
Welcome to TITAN Infrastructure Automation
```

## 2. Functions with parameters

Parameters allow a function to receive information.

```python
def check_server(server_name):
    print("Checking server:", server_name)

check_server("TITAN-WEB-01")
check_server("TITAN-DB-01")
check_server("TITAN-APP-01")
```

Output:

```text
Checking server: TITAN-WEB-01
Checking server: TITAN-DB-01
Checking server: TITAN-APP-01
```

- `server_name` is the parameter in the function definition.
- The server name string supplied in each call is an argument.
- Each call passes a different value to the same function.

## 3. Functions with multiple parameters

A function can accept multiple parameters:

```python
def server_status(server_name, cpu_usage):
    print("Server:", server_name)
    print("CPU Usage:", cpu_usage, "%")

server_status("TITAN-WEB-01", 45)
server_status("TITAN-DB-01", 85)
```

Output:

```text
Server: TITAN-WEB-01
CPU Usage: 45 %
Server: TITAN-DB-01
CPU Usage: 85 %
```

Arguments are passed in the same order as the parameters in this example.

## 4. Understanding `return`

A function can return a result to the code that called it:

```python
def calculate_available_storage(total, used):
    available = total - used
    return available

result = calculate_available_storage(100, 65)

print("Available Storage:", result, "GB")
```

Output:

```text
Available Storage: 35 GB
```

- `return available` sends the calculated value back to the caller.
- The caller assigns that value to `result`.
- `print()` displays information; `return` provides a value to the calling code.

## 5. Practical exercise: TITAN server monitoring functions

Create `infrastructure-monitoring/server_functions.py`:

```python
# TITAN Infrastructure - Reusable Server Functions

def check_server(server_name, cpu_usage, memory_usage):

    print("Server:", server_name)
    print("CPU Usage:", cpu_usage, "%")
    print("Memory Usage:", memory_usage, "%")

    if cpu_usage >= 90:
        print("CPU Status: CRITICAL")

    elif cpu_usage >= 80:
        print("CPU Status: WARNING")

    else:
        print("CPU Status: NORMAL")

    print("------------------------")


# Calling the function for different servers

check_server("TITAN-WEB-01", 45, 60)

check_server("TITAN-DB-01", 85, 75)

check_server("TITAN-APP-01", 95, 90)
```

Run the script from the `infrastructure-monitoring` directory:

```bash
python3 server_functions.py
```

### Verified terminal output

The user ran the script successfully. Their output (with minor differences in label capitalisation and punctuation) was:

```text
Server: TITAN-WEB-01
CPU Usage 45 %
Memory Usage: 60 %
CPU Status: Normal
-----------------------
Server: TITAN-DB-01
CPU Usage 85 %
Memory Usage: 75 %
CPU Status: Warning
-----------------------
Server: TITAN-APP-01
CPU Usage 95 %
Memory Usage: 90 %
CPU Status: Critical
```

The three server classifications are correct:
- 45% CPU is below 80%, so it is normal.
- 85% CPU is at least 80% but below 90%, so it is a warning.
- 95% CPU is at least 90%, so it is critical.

The differences in text formatting and capitalisation do not affect the logic or successful execution.

## 6. Why this matters in cloud infrastructure

Functions allow infrastructure scripts to reuse a single operation for multiple resources. A monitoring function can accept different server names and metrics without duplicating the monitoring logic. This makes automation easier to maintain and extend.

## Lesson completion

- [x] Understand what a function is.
- [x] Define and call a function.
- [x] Understand parameters and arguments.
- [x] Pass multiple parameters.
- [x] Understand the `return` statement.
- [x] Build and execute a reusable server-monitoring function.
- [x] Verify the three server CPU classifications.

**Status:** Completed — practical output verified.
