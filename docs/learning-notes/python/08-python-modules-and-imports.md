# Python Modules and Imports

## Lesson objective

Understand Python modules, how to import them, and how to use functions provided by a module. Modules help organise code and reuse existing functionality instead of implementing everything from scratch.

## 1. What is a module?

A Python module is a Python file (`.py`) containing code that can be imported and reused.

As a project grows, code can be organised into multiple files. Each Python file can act as a module.

Example project files:

```text
python-cloud-automation/
├── basics/
│   └── lesson01.py
└── infrastructure-monitoring/
    ├── server_functions.py
    ├── server_inventory.py
    ├── server_monitor.py
    └── system_info.py
```

## 2. Understanding `import`

Python uses the `import` keyword to load a module.

The `platform` module is part of Python's standard library and provides information about the platform on which Python is running.

```python
import platform

print("Operating System:", platform.system())
print("Machine:", platform.machine())
print("Python Version:", platform.python_version())
```

Explanation:

- `import platform` makes the module available to the script.
- `platform.system()` returns the operating system name.
- `platform.machine()` returns the machine architecture.
- `platform.python_version()` returns the Python version.
- The dot (`.`) notation accesses functions provided by the imported module.

## 3. Importing specific functions

Instead of importing the module and using its name as a prefix, we can import specific functions:

```python
from platform import system, machine

print("Operating System:", system())
print("Machine:", machine())
```

Both styles are valid. With `import platform`, call functions using `platform.function_name()`. With `from platform import system`, call the imported function using `system()`.

## 4. Practical exercise: TITAN System Information

Create `infrastructure-monitoring/system_info.py`:

```python
# TITAN Infrastructure - System Information

import platform

print("===== TITAN SYSTEM INFORMATION =====")

print("Operating System:", platform.system())
print("OS Release:", platform.release())
print("Machine Architecture:", platform.machine())
print("Processor:", platform.processor())
print("Python Version:", platform.python_version())

print("====================================")
```

Run the script from the `infrastructure-monitoring` directory:

```bash
python3 system_info.py
```

### User-verified terminal output

```text
===== TITAN SYSTEM INFORMATION =====
Operating System: Linux
OS Release: 6.18.58.1-microsoft-standard-WSL2
Machine Architecture: x86_64
Processor: x86_64
Python Version: 3.12.3
====================================
```

### Understanding the results

- **Operating System — Linux:** Python is running in the Ubuntu environment.
- **OS Release — 6.18.58.1-microsoft-standard-WSL2:** This identifies the WSL2 Linux kernel release.
- **Machine Architecture — x86_64:** The environment reports a 64-bit x86 machine architecture.
- **Processor — x86_64:** The platform module reports this processor identifier in the current environment.
- **Python Version — 3.12.3:** This is the Python interpreter version reported by the running script.

## 5. Why this matters in cloud infrastructure

Platform information can help automation scripts identify the environment they are running in. This is useful when scripts need to behave differently depending on operating system or architecture, or when recording system inventory details.

The `platform` module is part of Python's standard library, so it does not need to be installed separately.

## Lesson completion

- [x] Understand what a Python module is.
- [x] Understand the `import` statement.
- [x] Import a complete module.
- [x] Import selected functions from a module.
- [x] Use the built-in `platform` module.
- [x] Create and execute `system_info.py`.
- [x] Verify actual WSL2 system and Python information.

**Status:** Completed — practical output verified.
