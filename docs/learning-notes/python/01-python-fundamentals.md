# Python 01 – Fundamentals for Cloud Infrastructure Automation

## Learning objective

Learn the Python fundamentals needed for Linux administration, infrastructure monitoring and cloud automation. The focus is practical infrastructure scripting rather than general-purpose application development.

## Development environment

| Component | Configuration |
|---|---|
| Operating system | Ubuntu 24.04 LTS |
| Environment | WSL2 |
| Python | Python 3.12 |
| Editor | Visual Studio Code |
| Project | TITAN Cloud Infrastructure |
| Primary cloud platform | Microsoft Azure |

## 1. Running a Python program

Python source files use the `.py` extension. The Python interpreter executes the statements in the file.

Example:

```python
print("Hello, TITAN!")
print("Welcome to Python for Cloud Infrastructure Automation")
```

Run the file from the directory containing it:

```bash
python3 lesson01.py
```

Output:

```text
Hello, TITAN!
Welcome to Python for Cloud Infrastructure Automation
```

### The print() function

- `print()` is a built-in Python function.
- It displays values in the terminal.
- Text literals are enclosed in single or double quotation marks.
- Python normally executes statements from top to bottom.

## 2. Variables and assignment

A variable is a name that refers to a value. Variables let a script store information and reuse it.

Infrastructure example:

```python
server_name = "TITAN-LINUX-01"
cpu_usage = 45
memory_usage = 72
server_running = True
disk_usage = 78.5
```

| Variable | Example value | Purpose |
|---|---:|---|
| `server_name` | `"TITAN-LINUX-01"` | Server hostname |
| `cpu_usage` | `45` | CPU usage percentage |
| `memory_usage` | `72` | Memory usage percentage |
| `server_running` | `True` | Example server state |
| `disk_usage` | `78.5` | Disk usage percentage |

The equals sign (`=`) is the assignment operator. In `cpu_usage = 45`, it assigns the value `45` to the variable `cpu_usage`; it does not test mathematical equality.

## 3. Core data types

A data type describes the kind of value a variable refers to.

| Type | Meaning | Example | Infrastructure use |
|---|---|---|---|
| `str` | Text/string | `"TITAN-LINUX-01"` | Hostnames, resource names, IP addresses |
| `int` | Whole number | `45` | Counts, ports, whole-number metrics |
| `float` | Decimal number | `78.5` | Measurements and fractional metrics |
| `bool` | Boolean | `True` or `False` | Service or resource state |

### String – str

```python
server_name = "TITAN-LINUX-01"
```

Strings represent text. In infrastructure scripts they can hold hostnames, cloud resource names, regions and IP address text.

### Integer – int

```python
cpu_usage = 45
```

Integers represent whole numbers, such as counts or metrics represented without a fractional part.

### Float – float

```python
disk_usage = 78.5
```

Floats represent numbers with a decimal component. Monitoring systems often return fractional measurements.

### Boolean – bool

```python
server_running = True
```

A Boolean value is either `True` or `False`. Python capitalises these two literals. They are useful for representing states and the results of checks.

## 4. Inspecting a value with type()

The built-in `type()` function reports the type of a value.

```python
cpu_usage = 45
print(type(cpu_usage))
```

Output:

```text
<class 'int'>
```

For the server variables:

```python
print(type(server_name))
print(type(cpu_usage))
print(type(memory_usage))
print(type(server_running))
print(type(disk_usage))
```

Expected types:

```text
<class 'str'>
<class 'int'>
<class 'int'>
<class 'bool'>
<class 'float'>
```

## 5. Practical – display server information

File: `python-cloud-automation/basics/lesson01.py`

```python
# Server information

server_name = "TITAN-LINUX-01"
cpu_usage = 45
memory_usage = 72
server_running = True
disk_usage = 78.5

# Display server information

print("Server Name:", server_name)
print("CPU Usage:", cpu_usage, "%")
print("Memory Usage:", memory_usage, "%")
print("Server Running:", server_running)
print("Disk Usage:", disk_usage, "%")

# Identify variable data types

print("Server Name Type:", type(server_name))
print("CPU Usage Type:", type(cpu_usage))
print("Memory Usage Type:", type(memory_usage))
print("Server Running Type:", type(server_running))
print("Disk Usage Type:", type(disk_usage))
```

### Verified practical output

```text
Server Name: TITAN-LINUX-01
CPU Usage: 45 %
Memory Usage: 72 %
Server Running: True
Disk Usage: 78.5 %
Server Name Type: <class 'str'>
CPU Usage Type: <class 'int'>
Memory Usage Type: <class 'int'>
Server Running Type: <class 'bool'>
Disk Usage Type: <class 'float'>
```

## 6. Key takeaways

1. Python programs can be saved in `.py` files and run with the Python interpreter.
2. `print()` displays information in the terminal.
3. Variables give names to values so they can be reused.
4. `=` assigns a value to a variable.
5. The core types practised here are `str`, `int`, `float` and `bool`.
6. `type()` identifies the type of a value.
7. Choosing suitable data types matters when collecting and processing infrastructure information.

## 7. Practical completion

- [x] First Python program executed.
- [x] Variables created and used.
- [x] String type practised.
- [x] Integer type practised.
- [x] Float type practised.
- [x] Boolean type practised.
- [x] `type()` used to inspect values.
- [x] Server information script executed and output verified.

**Next topic:** Python operators and comparisons for infrastructure monitoring and threshold-based alerts.
