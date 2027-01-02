# 10 – Python File Handling

## Learning objectives

By the end of this lesson, you should understand how Python works with files and how to generate a simple infrastructure report.

- Open files using Python's `open()` function.
- Understand the file modes `r`, `w`, `a`, and `x`.
- Read and write text files.
- Use `with open()` as a context manager.
- Understand newline characters (\n) and formatted strings (f-strings).
- Generate a text report from infrastructure inventory data.

## 1. Why file handling matters in cloud infrastructure

Infrastructure automation often needs to save information beyond the lifetime of a running Python program. Examples include:

- Saving server inventory reports.
- Writing automation execution logs.
- Recording deployment results.
- Storing health-check summaries.
- Reading configuration or input files.

For this lesson, we generate a local text report from sample server data. The data is illustrative; this exercise does not connect to or monitor live cloud resources.

## 2. The open() function

Python uses the built-in `open()` function to open a file.

Syntax:

```python
file = open("filename.txt", "mode")
```

- The first argument is the file name or path.
- The second argument specifies what you want to do with the file.
- The returned file object provides methods such as `read()` and `write()`.

## 3. Common file modes

| Mode | Purpose | Behaviour |
|---|---|---|
| `"r"` | Read | Opens an existing file for reading. This is the default mode. |
| `"w"` | Write | Creates a file or replaces its existing contents. |
| `"a"` | Append | Creates a file if needed, or adds content at the end. |
| `"x"` | Exclusive creation | Creates a new file and fails if that file already exists. |

Important distinction:

- `"w"` can overwrite existing report data.
- `"a"` preserves existing content and adds new content after it.

Choose the mode deliberately when writing automation scripts.

## 4. Reading and writing files

### Writing

The `write()` method writes a string to an open file.

```python
file = open("report.txt", "w")
file.write("TITAN infrastructure report")
file.close()
```

The `close()` method closes the file. Closing a file is important because it allows Python to finish writing and release the file resource.

### Reading

The `read()` method reads the contents of a file opened in read mode.

```python
file = open("report.txt", "r")
content = file.read()
print(content)
file.close()
```

## 5. Using with open()

A safer and cleaner approach is to use a `with` statement:

```python
with open("report.txt", "w") as file:
    file.write("TITAN infrastructure report")
```

Explanation:

- `with` starts a context manager.
- `open(..., "w")` opens the file in write mode.
- `as file` gives the opened file object the variable name `file`.
- The indented block contains the file operations.
- When the block finishes, Python automatically closes the file, including when an exception occurs during the block.

This avoids forgetting to close the file manually.

## 6. Newline character: \n

The sequence `\n` represents a newline character. It moves the next written text to a new line.

For example:

```python
file.write("Server: TITAN-WEB-01\n")
file.write("CPU Usage: 45%\n")
```

The resulting text is:

```text
Server: TITAN-WEB-01
CPU Usage: 45%
```

Without `\n`, consecutive writes would be placed next to each other on the same line. Two newline characters (`\n\n`) leave a blank line between sections.

## 7. Formatted strings (f-strings)

An f-string is a string prefixed with the letter `f`. It allows Python expressions inside curly braces `{}` to be evaluated and their values inserted into the string.

```python
server_name = "TITAN-WEB-01"
cpu_usage = 75

print("Server: {server_name}")
print(f"Server: {server_name}")
print(f"Server {server_name} has CPU usage of {cpu_usage}%")
```

Output:

```text
Server: {server_name}
Server: TITAN-WEB-01
Server TITAN-WEB-01 has CPU usage of 75%
```

The first print statement is an ordinary string, so Python prints the braces and variable name literally. The second and third statements use f-strings, so Python substitutes the variable values.

F-strings are useful for readable reports, status messages and log entries.

## 8. Practical exercise: Generate a server report

File: `infrastructure-monitoring/server_report.py`

```python
servers = [
    {
        "name": "TITAN-WEB-01",
        "cpu_usage": 45,
        "status": "Running"
    },
    {
        "name": "TITAN-DB-01",
        "cpu_usage": 85,
        "status": "Running"
    },
    {
        "name": "TITAN-APP-01",
        "cpu_usage": 95,
        "status": "Stopped"
    }
]

with open("server_report.txt", "w") as file:

    file.write("===== TITAN INFRASTRUCTURE REPORT =====\n\n")

    for server in servers:

        file.write(f"Server: {server['name']}\n")
        file.write(f"CPU Usage: {server['cpu_usage']}%\n")
        file.write(f"Status: {server['status']}\n")
        file.write("--------------------------------\n")

print("Infrastructure report generated successfully")
```

### Understanding the important lines

- `servers` is a list containing three dictionaries.
- Each dictionary stores the name, CPU usage and status of one sample server.
- `with open("server_report.txt", "w") as file:` opens the output file in write mode.
- `for server in servers:` processes one dictionary at a time. The loop variable `server` refers to the current dictionary.
- `server['name']`, `server['cpu_usage']` and `server['status']` retrieve values from that dictionary.
- The f-strings insert those values into the report.
- `\n` separates the report lines.
- The report file is automatically closed when the `with` block ends.

Run the program:

```bash
python3 server_report.py
```

Expected terminal message:

```text
Infrastructure report generated successfully
```

View the generated file:

```bash
cat server_report.txt
```

Verified report content:

```text
===== TITAN INFRASTRUCTURE REPORT =====

Server: TITAN-WEB-01
CPU Usage: 45%
Status: Running
--------------------------------
Server: TITAN-DB-01
CPU Usage: 85%
Status: Running
--------------------------------
Server: TITAN-APP-01
CPU Usage: 95%
Status: Stopped
--------------------------------
```

## 9. Practical experiment: Append mode

After generating the report, add the following code before the final print statement:

```python
with open("server_report.txt", "a") as file:
    file.write("\nReport generated by TITAN automation.\n")
```

Run the script and inspect the report again:

```bash
python3 server_report.py
cat server_report.txt
```

The report content remains, and the additional message is added at the end:

```text
Report generated by TITAN automation.
```

Running the script again appends another copy of the message. This is expected because append mode does not replace the existing file contents.

## 10. Key takeaways

- Use `open()` to access files.
- Use `read()` to retrieve file contents and `write()` to write strings.
- Understand the difference between read, write, append and exclusive-create modes.
- Prefer `with open()` because it automatically closes the file.
- Use `\n` to control line breaks.
- Use f-strings to insert variable values into text.
- Be careful with write mode because it replaces existing file contents.

## Lesson completion checklist

- [x] Understood the purpose of file handling.
- [x] Learned common file modes.
- [x] Practised writing a server report.
- [x] Viewed the generated report using `cat`.
- [x] Understood newline characters and f-strings.
- [x] Tested append mode and observed that existing report content is preserved.

**Next learning area:** Exception handling and error management in Python automation.
