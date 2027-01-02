# Python Conditional Statements

## Lesson objective

Learn how to make decisions in Python using `if`, `elif`, and `else`. Conditional statements are fundamental to cloud and infrastructure automation because scripts need to respond differently depending on system conditions.

## 1. The `if` statement

The `if` statement executes its indented code block only when its condition is `True`.

```python
cpu_usage = 45

if cpu_usage > 80:
    print("WARNING: High CPU usage")
```

Since CPU usage is 45, the condition is false and the message is not printed.

## 2. The `if` and `else` statements

The `else` block executes when the `if` condition is false.

```python
cpu_usage = 45

if cpu_usage > 80:
    print("WARNING: High CPU usage")
else:
    print("CPU usage is normal")
```

Output:

```text
CPU usage is normal
```

## 3. The `if`, `elif`, and `else` statements

Use `elif` (else if) to check another condition when earlier conditions are false.

```python
cpu_usage = 85

if cpu_usage >= 90:
    print("CRITICAL: CPU usage")
elif cpu_usage >= 80:
    print("WARNING: CPU usage")
else:
    print("NORMAL: CPU usage")
```

Output:

```text
WARNING: CPU usage
```

Python evaluates the conditions from top to bottom and executes the first matching branch. The remaining branches are skipped.

## 4. Important syntax concepts

| Syntax | Purpose |
|---|---|
| `if` | Starts a condition |
| `elif` | Checks another condition if previous conditions were false |
| `else` | Handles all remaining cases |
| `:` | Marks the beginning of a code block |
| Indentation | Defines which statements belong to a block |

Python uses indentation, normally four spaces, to identify statements inside a conditional block.

## 5. Practical exercise: TITAN CPU monitoring

Create the file `infrastructure-monitoring/cpu_monitor.py`:

```python
# TITAN Infrastructure - CPU Monitoring

cpu_usage = 85

if cpu_usage >= 90:
    print("CRITICAL: CPU usage is very high")

elif cpu_usage >= 80:
    print("WARNING: CPU usage is high")

else:
    print("NORMAL: CPU usage is healthy")

print("Current CPU Usage:", cpu_usage, "%")
```

Run it from the `infrastructure-monitoring` directory:

```bash
python3 cpu_monitor.py
```

### Verified output

```text
WARNING: CPU usage is high
Current CPU Usage: 85 %
```

### Explanation of the result

With `cpu_usage = 85`:

1. `cpu_usage >= 90` evaluates to `False`.
2. `cpu_usage >= 80` evaluates to `True`.
3. Python executes the `elif` block and prints the warning.
4. The `else` block is skipped.

## 6. Why this matters in cloud infrastructure

Conditional statements allow monitoring and automation scripts to take different paths depending on measured conditions. For example, a script can classify CPU usage, check whether a service is running, or decide whether disk capacity needs attention.

This is a foundation for building more useful infrastructure monitoring and automation scripts.

## Lesson completion

- [x] Understand the `if` statement.
- [x] Understand `if` and `else`.
- [x] Understand `elif` and condition evaluation order.
- [x] Understand colons and indentation.
- [x] Create and execute `cpu_monitor.py`.
- [x] Verify the actual terminal output.

**Status:** Completed — practical output verified.
