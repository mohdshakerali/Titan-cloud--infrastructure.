# Python Loops: for and while

## Lesson objective

Learn how Python repeats instructions using `for` and `while` loops. Loops are useful in cloud infrastructure automation because the same operation often needs to be performed across multiple servers, resources, or monitoring cycles.

## 1. The `for` loop

A `for` loop processes items in an iterable, such as a list, one at a time.

```python
servers = ["SERVER-01", "SERVER-02", "SERVER-03"]

for server in servers:
    print("Checking:", server)
```

Output:

```text
Checking: SERVER-01
Checking: SERVER-02
Checking: SERVER-03
```

### Understanding the loop variable

In this statement:

```python
for server in servers:
```

- `servers` is the existing list containing all server names.
- `server` is the loop variable. We choose this name.
- Python assigns one item from `servers` to `server` during each iteration.
- The indented statements run once for each item.

The loop variable does not need to have the same name as the list. For example, `for machine in servers:` also works. Python assigns each item to the name chosen after `for`.

### Iteration example

For a list containing three server names:

| Iteration | Value assigned to `server` |
|---|---|
| 1 | SERVER-01 |
| 2 | SERVER-02 |
| 3 | SERVER-03 |

## 2. The `range()` function

Use `range()` when you want to repeat an operation a specific number of times.

```python
for number in range(5):
    print("Monitoring cycle:", number)
```

Output:

```text
Monitoring cycle: 0
Monitoring cycle: 1
Monitoring cycle: 2
Monitoring cycle: 3
Monitoring cycle: 4
```

`range(5)` starts at 0 and stops before 5.

To start at 1 and stop before 6:

```python
for number in range(1, 6):
    print("Monitoring cycle:", number)
```

## 3. The `while` loop

A `while` loop repeats as long as its condition remains `True`.

```python
cpu_usage = 85

while cpu_usage > 80:
    print("High CPU usage detected")
    cpu_usage = cpu_usage - 10

print("CPU usage is now normal")
```

Output:

```text
High CPU usage detected
CPU usage is now normal
```

Explanation:

1. CPU usage starts at 85, so the condition is true and the loop runs.
2. The script subtracts 10, making CPU usage 75.
3. The condition `75 > 80` is false, so the loop stops.
4. Python continues to the statement after the loop.

**Important:** Make sure a `while` loop has a way for its condition to become false. Otherwise, it can run indefinitely.

## 4. Practical exercise: TITAN multiple-server monitoring

Create `infrastructure-monitoring/server_monitor.py`:

```python
# TITAN Infrastructure - Multiple Server Monitoring

servers = ["SERVER-01", "SERVER-02", "SERVER-03"]

for server in servers:
    print("Checking server:", server)
    print("Status: Monitoring active")
    print("------------------------")
```

Run the script from the `infrastructure-monitoring` directory:

```bash
python3 server_monitor.py
```

### User-verified terminal output

The practical was run successfully with five server entries:

```text
Checking server: Server 01
Status: Monitoring active
--------------------------
Checking server: Server 02
Status: Monitoring active
--------------------------
Checking server: Server 03
Status: Monitoring active
--------------------------
Checking server: Server 04
Status: Monitoring active
--------------------------
Checking server: Server 05
Status: Monitoring active
--------------------------
```

The loop processed all five entries. The list can contain more or fewer servers; the loop runs once for every item in it.

## 5. Why this matters in cloud infrastructure

Loops help automate repeated work across infrastructure resources. For example, a script can iterate over a list of servers, inspect each resource, or repeat a monitoring operation. This avoids writing a separate block of code for every item.

## Lesson completion

- [x] Understand the `for` loop.
- [x] Understand how the loop variable receives one item at a time.
- [x] Understand `range()` and its stopping behaviour.
- [x] Understand the `while` loop and its condition.
- [x] Create and execute `server_monitor.py`.
- [x] Verify a loop processing five server entries.

**Status:** Completed — practical output verified.
