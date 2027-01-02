# Python Lists and Dictionaries

## Lesson objective

Learn how to store, access, update, and remove data using Python lists and dictionaries. These structures are useful for representing infrastructure inventories containing multiple servers and their properties.

## 1. Lists

A list stores multiple items in order, inside square brackets `[]`.

```python
servers = ["SERVER-01", "SERVER-02", "SERVER-03"]

print(servers)
```

Output:

```text
['SERVER-01', 'SERVER-02', 'SERVER-03']
```

### Accessing list items

Python list indexing starts at zero:

```python
servers = ["SERVER-01", "SERVER-02", "SERVER-03"]

print(servers[0])
print(servers[1])
print(servers[2])
```

Output:

```text
SERVER-01
SERVER-02
SERVER-03
```

### Adding an item

Use `.append()` to add an item to the end of a list:

```python
servers.append("SERVER-04")
print(servers)
```

Output:

```text
['SERVER-01', 'SERVER-02', 'SERVER-03', 'SERVER-04']
```

### Removing an item

Use `.remove()` to remove a matching value:

```python
servers.remove("SERVER-02")
print(servers)
```

Output:

```text
['SERVER-01', 'SERVER-03', 'SERVER-04']
```

## 2. Dictionaries

A dictionary stores information as key-value pairs, using curly braces `{}`.

```python
server = {
    "name": "TITAN-SERVER-01",
    "ip": "192.168.1.10",
    "cpu_usage": 75,
    "status": "Running"
}
```

In this example, `name`, `ip`, `cpu_usage`, and `status` are keys. Their associated values describe the server.

| Key | Value |
|---|---|
| `name` | TITAN-SERVER-01 |
| `ip` | 192.168.1.10 |
| `cpu_usage` | 75 |
| `status` | Running |

### Accessing dictionary values

Use the key inside square brackets:

```python
print(server["name"])
print(server["ip"])
print(server["cpu_usage"])
print(server["status"])
```

### Updating a value

Assign a new value to an existing key:

```python
server["cpu_usage"] = 90
print(server["cpu_usage"])
```

Output:

```text
90
```

### Adding a new key-value pair

Assign a value to a new key:

```python
server["memory_usage"] = 65
print(server["memory_usage"])
```

Output:

```text
65
```

## 3. Combining lists and dictionaries

A useful infrastructure pattern is to store multiple server dictionaries inside one list. The list holds the collection, and each dictionary describes one server.

```python
servers = [
    {
        "name": "TITAN-WEB-01",
        "ip": "192.168.1.10",
        "cpu_usage": 45,
        "status": "Running"
    },
    {
        "name": "TITAN-DB-01",
        "ip": "192.168.1.20",
        "cpu_usage": 85,
        "status": "Running"
    },
    {
        "name": "TITAN-APP-01",
        "ip": "192.168.1.30",
        "cpu_usage": 95,
        "status": "Stopped"
    }
]

for server in servers:
    print("Server:", server["name"])
    print("IP Address:", server["ip"])
    print("CPU Usage:", server["cpu_usage"], "%")
    print("Status:", server["status"])
    print("------------------------")
```

The `for` loop processes one dictionary at a time. Within each iteration, expressions such as `server["name"]` retrieve values from the current dictionary.

## 4. Practical exercise: TITAN Infrastructure Inventory

Create `infrastructure-monitoring/server_inventory.py`:

```python
# TITAN Infrastructure - Server Inventory

servers = [
    {
        "name": "TITAN-WEB-01",
        "ip": "192.168.1.10",
        "cpu_usage": 45,
        "memory_usage": 60,
        "status": "Running"
    },
    {
        "name": "TITAN-DB-01",
        "ip": "192.168.1.20",
        "cpu_usage": 85,
        "memory_usage": 75,
        "status": "Running"
    },
    {
        "name": "TITAN-APP-01",
        "ip": "192.168.1.30",
        "cpu_usage": 95,
        "memory_usage": 90,
        "status": "Stopped"
    }
]

for server in servers:
    print("Server:", server["name"])
    print("IP Address:", server["ip"])
    print("CPU Usage:", server["cpu_usage"], "%")
    print("Memory Usage:", server["memory_usage"], "%")
    print("Status:", server["status"])
    print("------------------------")
```

Run the script from the `infrastructure-monitoring` directory:

```bash
python3 server_inventory.py
```

### Verified terminal output

```text
Server: TITAN-WEB-01
IP Address: 192.168.1.10
CPU Usage: 45 %
Memory Usage: 60 %
Status: Running
------------------------
Server: TITAN-DB-01
IP Address: 192.168.1.20
CPU Usage: 85 %
Memory Usage: 75 %
Status: Running
------------------------
Server: TITAN-APP-01
IP Address: 192.168.1.30
CPU Usage: 95 %
Memory Usage: 90 %
Status: Stopped
------------------------
```

## 5. Why this matters in cloud infrastructure

Lists and dictionaries provide a basic way to represent collections of infrastructure resources and their properties. Later, similar structures will help us work with data returned by cloud APIs and SDKs, including server names, resource identifiers, addresses, tags, and status information.

## Lesson completion

- [x] Understand lists and zero-based indexing.
- [x] Add and remove list items.
- [x] Understand dictionary key-value pairs.
- [x] Access and update dictionary values.
- [x] Combine a list of dictionaries.
- [x] Iterate over server records using a `for` loop.
- [x] Create and run `server_inventory.py`.
- [x] Verify the actual terminal output.

**Status:** Completed — practical output verified.
