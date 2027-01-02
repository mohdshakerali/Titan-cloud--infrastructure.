# 11 – Python Exception Handling

## Learning objectives

By the end of this lesson, you should understand how to handle errors in Python automation programs.

- Understand what an exception is and why exception handling is useful.
- Use `try` and `except` to handle errors.
- Understand the `else` and `finally` blocks.
- Handle specific exception types such as `FileNotFoundError`, `ValueError`, and `ZeroDivisionError`.
- Use `as error` to inspect an exception message.
- Combine exception handling with conditional validation.
- Apply these concepts to small infrastructure-oriented examples.

## 1. What is an exception?

An exception is an event that occurs during program execution when Python encounters a situation it cannot process normally.

For example, attempting to open a file that does not exist raises `FileNotFoundError`. Attempting to convert non-numeric text into an integer raises `ValueError`.

Without a suitable handler, an unhandled exception stops the normal execution of the program and Python displays a traceback.

In infrastructure automation, errors can occur when:

- A configuration file is missing.
- A file cannot be accessed because of permissions.
- An input value is not in the expected format.
- A calculation is invalid.
- A cloud API or operating-system operation fails.

Exception handling allows a program to respond to anticipated failures in a controlled way.

## 2. try and except

The `try` block contains code that might raise an exception. An `except` block handles a matching exception.

Basic syntax:

```python
try:
    # Code that might raise an exception

except SomeException:
    # Handle that exception
```

### Practical: Missing configuration file

File: `infrastructure-monitoring/exception_demo.py`

```python
print("===== TITAN CONFIGURATION CHECK =====")

try:
    with open("server_config.txt", "r") as file:
        content = file.read()

    print("Configuration file found!")
    print(content)

except FileNotFoundError:
    print("ERROR: Server configuration file not found!")

print("===== CHECK COMPLETED =====")
```

When `server_config.txt` was absent, the verified output was:

```text
===== TITAN CONFIGURATION CHECK =====
ERROR: Server configuration file not found!
===== CHECK COMPLETED =====
```

Python attempted to open the file, raised `FileNotFoundError`, and ran the matching `except` block. Execution then continued after the exception-handling structure.

When the file was created with this content:

```text
SERVER_NAME=TITAN-WEB-01
CPU_THRESHOLD=80
ENVIRONMENT=PRODUCTION
```

the verified output was:

```text
===== TITAN CONFIGURATION CHECK =====
Configuration file found!
SERVER_NAME=TITAN-WEB-01
CPU_THRESHOLD=80
ENVIRONMENT=PRODUCTION
===== CHECK COMPLETED =====
```

The file opened successfully, so the `except FileNotFoundError` block was skipped.

## 3. else and finally

Python supports two additional blocks in an exception-handling structure.

| Block | When it executes |
|---|---|
| `try` | Runs the statements being attempted. |
| `except` | Runs when a matching exception is raised in the `try` block. |
| `else` | Runs when the `try` block completes without an exception. |
| `finally` | Runs whether an exception occurred or not. |

Example:

```python
print("===== TITAN CONFIGURATION CHECK =====")

try:
    with open("server_config.txt", "r") as file:
        content = file.read()

except FileNotFoundError:
    print("ERROR: Server configuration file not found!")

else:
    print("Configuration file found!")
    print(content)

finally:
    print("Configuration check process finished.")

print("===== CHECK COMPLETED =====")
```

### Successful path

When the configuration file existed, the observed output included:

```text
===== TITAN CONFIGURATION CHECK =====
Configuration file found!
SERVER_NAME=TITAN-WEB-01
CPU_THRESHOLD=80
ENVIRONMENT=PRODUCTION
Configuration check process finished.
===== CHECK COMPLETED =====
```

The `else` and `finally` blocks both executed.

### Failure path

When the file was temporarily renamed so that the requested name no longer existed, the observed output was:

```text
===== TITAN CONFIGURATION CHECK =====
ERROR: Server configuration file not found!
Configuration check process finished.
===== CHECK COMPLETED =====
```

The `except` and `finally` blocks executed. The `else` block was skipped.

Note: `with open()` already closes the file automatically when its block exits. The `finally` block in this exercise demonstrates execution behaviour; it is not needed to close this file manually.

## 4. Common exception types

| Exception | Typical cause |
|---|---|
| `FileNotFoundError` | A requested file or directory does not exist. |
| `PermissionError` | The process does not have the required access permission. |
| `ValueError` | A value has the right general type but an unsuitable value for an operation, such as converting non-numeric text with `int()`. |
| `ZeroDivisionError` | A number is divided by zero. |
| `TypeError` | An operation or function receives an incompatible type. |

Prefer handling a specific exception when the failure is known and can be handled meaningfully.

## 5. Handling ValueError with user input

The built-in `input()` function returns text (a string), even when the user types digits. The `int()` function attempts to convert that text into an integer.

File: `infrastructure-monitoring/exception_types.py`

Initial example:

```python
print("===== TITAN RESOURCE VALIDATION =====")

try:
    cpu_usage = int(input("Enter CPU usage: "))

    print("CPU usage:", cpu_usage)

except ValueError:
    print("ERROR: Please enter a valid number.")

finally:
    print("Resource validation process finished.")
```

Verified tests:

- Input `85`: converted successfully and displayed as CPU usage.
- Input `as`: raised `ValueError`, which was handled by the matching `except` block.
- The `finally` message appeared in both cases.

## 6. Handling multiple specific exceptions

A program can have more than one `except` block. Python checks the handlers and executes the first matching one.

```python
print("===== TITAN RESOURCE VALIDATION =====")

try:
    cpu_usage = int(input("Enter CPU usage: "))
    result = 100 / cpu_usage

    print("CPU Usage:", cpu_usage)
    print("Resource calculation:", result)

except ValueError:
    print("ERROR: Please enter a valid number.")

except ZeroDivisionError:
    print("ERROR: CPU usage cannot be zero for this calculation.")

finally:
    print("Resource validation process finished.")
```

Verified outcomes:

| Input | Outcome |
|---|---|
| `85` | Successful conversion and calculation. |
| `as` | `ValueError` handled. |
| `0` | `ZeroDivisionError` handled. |

The division by zero is deliberately used as a learning example; it is not a real CPU-monitoring formula.

## 7. Combining conditions with exception handling

Exception handling and validation solve related but different problems:

- Exception handling responds when an operation raises an exception.
- Conditional statements check whether a successfully obtained value meets the program's rules.

For this exercise, CPU usage is treated as a percentage in the range 0 to 100. Zero is a valid reading, so the calculation is skipped when the value is zero.

Updated `exception_types.py`:

```python
print("===== TITAN RESOURCE VALIDATION =====")

try:
    cpu_usage = int(input("Enter CPU usage (0-100): "))

    if cpu_usage < 0 or cpu_usage > 100:
        print("ERROR: CPU usage must be between 0 and 100.")

    else:
        print("CPU Usage:", cpu_usage)
        print("Resource calculation:", 100 / cpu_usage if cpu_usage != 0 else "Not applicable")

except ValueError:
    print("ERROR: Please enter a valid number.")

finally:
    print("Resource validation process finished.")
```

Verified outcomes:

| Input | Verified behaviour |
|---|---|
| `25` | Accepted; calculation result was `4.0`. |
| `0` | Accepted; calculation displayed `Not applicable`. |
| `-10` | Rejected because it was below the allowed range. |
| `150` | Rejected because it was above the allowed range. |
| `as` | `ValueError` handled with a useful message. |

The conditional expression in the calculation line is:

```python
100 / cpu_usage if cpu_usage != 0 else "Not applicable"
```

It calculates the result when the value is not zero; otherwise it returns the text `"Not applicable"`. This prevents division by zero.

## 8. General exception handling and inspecting an error

A general fallback handler can catch ordinary exceptions that were not caught by earlier, more specific handlers.

```python
except Exception as error:
    print("UNEXPECTED ERROR:", error)
```

- `Exception` is the general exception class used here.
- `as error` assigns the caught exception object to the variable `error`.
- Printing `error` displays its message.

Practical example, file: `infrastructure-monitoring/unexpected_error.py`

```python
print("===== TITAN AUTOMATION CHECK =====")

try:
    server_count = int(input("Enter number of servers: "))

    result = 100 / server_count

    print("Server count:", server_count)
    print("Calculation result:", result)

except ValueError:
    print("ERROR: Please enter a valid number.")

except ZeroDivisionError:
    print("ERROR: Server count cannot be zero.")

except Exception as error:
    print("UNEXPECTED ERROR:", error)

finally:
    print("TITAN automation check completed.")
```

Verified tests:

| Input | Outcome |
|---|---|
| `5` | Calculation succeeded; result was `20.0`. |
| `0` | `ZeroDivisionError` handler displayed the specific message. |
| `abc` | `ValueError` handler displayed the invalid-number message. |

The general `Exception` handler was not used in these tests because the specific handlers matched first.

Use specific exception handlers for errors you expect and know how to handle. Keep a general handler as a carefully considered fallback, rather than using it to hide programming errors.

## 9. Key takeaways

- An exception is an error event during program execution.
- Use `try` for code that might raise an exception.
- Use `except` to handle a matching exception.
- Use `else` for code that should run only when the `try` block succeeds.
- Use `finally` for code that should run regardless of success or failure.
- Handle known errors with specific exception types.
- Use `as error` to access the caught exception and its message.
- Combine conditions with exception handling to validate values as well as handle runtime errors.
- Do not silently suppress errors; provide useful messages and handle failures intentionally.

## Lesson completion checklist

- [x] Understood what exceptions are and why handling them matters.
- [x] Used `try` and `except` to handle a missing file.
- [x] Tested successful and unsuccessful file-reading paths.
- [x] Learned the roles of `else` and `finally`.
- [x] Handled `ValueError` and `ZeroDivisionError`.
- [x] Combined exception handling with CPU percentage validation.
- [x] Used a general `Exception` handler with `as error`.
- [x] Verified practical outputs in Ubuntu on WSL.

**Next learning area:** Continue Python for Cloud Infrastructure Automation with the next lesson in the learning sequence.
