# Python Strings and String Manipulation

## Lesson objective

Learn how to work with text in Python using string methods, searches, replacements, concatenation, and formatted strings. These skills are useful when handling infrastructure names, configuration values, resource identifiers, and API data.

## 1. What is a string?

A string is a sequence of characters enclosed in single or double quotes.

```python
server_name = "TITAN-WEB-01"
ip_address = "192.168.1.10"
cloud_provider = "Azure"

print(server_name)
print(ip_address)
print(cloud_provider)
```

Both single and double quotes can be used:

```python
name = "TITAN-WEB-01"
provider = 'Azure'
```

## 2. Converting text to uppercase and lowercase

Python provides string methods to change letter case.

```python
server_name = "titan-web-01"

print(server_name.upper())
print(server_name.lower())
print(server_name.capitalize())
```

Output:

```text
TITAN-WEB-01
titan-web-01
Titan-web-01
```

These methods are useful when standardising text. Note that `.upper()` changes letter case; it does not remove spaces.

## 3. Removing unnecessary spaces

Input data can contain unwanted whitespace at the beginning or end of a string.

Use `.strip()` to remove whitespace from both ends:

```python
server_name = "   TITAN-WEB-01   "
clean_name = server_name.strip()

print(clean_name)
```

Output:

```text
TITAN-WEB-01
```

Other useful methods:

| Method | Purpose |
|---|---|
| `.strip()` | Removes whitespace from both ends |
| `.lstrip()` | Removes whitespace from the left |
| `.rstrip()` | Removes whitespace from the right |

These methods do not remove spaces from the middle of a string.

## 4. Replacing text

Use `.replace()` to replace one piece of text with another:

```python
server_name = "TITAN-WEB-01"
updated_name = server_name.replace("WEB", "APP")

print(updated_name)
```

Output:

```text
TITAN-APP-01
```

## 5. Checking whether text exists

Useful string checks include `.startswith()`, `.endswith()`, and `.find()`.

```python
server_name = "TITAN-WEB-01"

print(server_name.startswith("TITAN"))
print(server_name.endswith("01"))
print(server_name.find("WEB"))
```

Output:

```text
True
True
6
```

- `.startswith()` checks whether the string begins with the supplied text.
- `.endswith()` checks whether the string ends with the supplied text.
- `.find()` returns the starting index of the first match. If no match is found, it returns `-1`.
- Python string indexes start at zero.

You can also use the `in` operator to check whether a substring exists:

```python
print("WEB" in server_name)
```

## 6. Combining strings

The `+` operator concatenates strings:

```python
provider = "Azure"
resource = "Virtual Machine"

description = provider + " " + resource
print(description)
```

Output:

```text
Azure Virtual Machine
```

### Using f-strings

An f-string inserts variable values into a string using curly braces:

```python
server_name = "TITAN-WEB-01"
cpu_usage = 75

print(f"Server {server_name} has CPU usage of {cpu_usage}%")
```

Output:

```text
Server TITAN-WEB-01 has CPU usage of 75%
```

## 7. Practical exercise: TITAN Server Name Validator

Create `infrastructure-monitoring/server_name_validator.py`:

```python
# TITAN Infrastructure - Server Name Validator

server_name = "   titan-web-01   "

# Clean server name
clean_name = server_name.strip()

# Standardise server name
clean_name = clean_name.upper()

# Validate server name
print("Server Name:", clean_name)

print("Starts with TITAN:", clean_name.startswith("TITAN"))

print("Contains WEB:", "WEB" in clean_name)

print(f"Validated Server: {clean_name}")
```

Run the script:

```bash
python3 server_name_validator.py
```

### Verified output

```text
Server Name: TITAN-WEB-01
Starts with TITAN: True
Contains WEB: True
Validated Server: TITAN-WEB-01
Original: '   titan-web-01   '
After uppercase: '   TITAN-WEB-01   '
After strip: 'titan-web-01'
After both: 'TITAN-WEB-01'
```

The additional diagnostic lines were produced by the user's temporary `repr()` experiment.

## 8. Understanding the whitespace validation issue

The original input was:

```python
server_name = "   titan-web-01   "
```

Applying `.upper()` alone produces:

```text
'   TITAN-WEB-01   '
```

The leading spaces remain. Therefore:

```python
server_name.upper().startswith("TITAN")
```

returns `False`, because the first characters are spaces, not the letters `TITAN`.

Applying `.strip()` removes the leading and trailing whitespace. Chaining both methods is also valid:

```python
clean_name = server_name.strip().upper()
```

The result is `TITAN-WEB-01`, and the prefix check returns `True`.

### Why `repr()` is useful

The built-in `repr()` function displays a representation of a value that makes whitespace easier to inspect:

```python
print("Original:", repr(server_name))
print("After uppercase:", repr(server_name.upper()))
print("After strip:", repr(server_name.strip()))
print("After both:", repr(server_name.strip().upper()))
```

This helps reveal invisible leading and trailing spaces during debugging.

## 9. Why this matters in cloud infrastructure

Cloud automation frequently processes names, identifiers, configuration values, and API data. Cleaning and standardising strings before validation can prevent errors caused by unexpected whitespace or inconsistent letter case.

## Lesson completion

- [x] Understand strings and quoting.
- [x] Convert text to uppercase and lowercase.
- [x] Remove leading and trailing whitespace.
- [x] Replace text.
- [x] Check prefixes, suffixes, and substrings.
- [x] Combine strings and use f-strings.
- [x] Build and execute a server-name validator.
- [x] Diagnose a failed prefix check caused by leading spaces.
- [x] Verify the result using `repr()`.

**Status:** Completed — practical and whitespace debugging verified.
