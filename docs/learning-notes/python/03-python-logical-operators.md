# Python Logical Operators

## Lesson objective

Learn how Python combines or reverses Boolean conditions using the logical operators `and`, `or`, and `not`. These operators are useful in infrastructure monitoring and automation when a decision depends on one or more conditions.

## 1. The three logical operators

| Operator | Meaning | Result |
|---|---|---|
| `and` | Both conditions must be true | True only when both operands are true |
| `or` | At least one condition must be true | True when one or both operands are true |
| `not` | Reverses a Boolean result | True becomes False; False becomes True |

## 2. Infrastructure example

Assume the following server metrics:

```python
cpu_usage = 85
memory_usage = 90
server_running = True
```

### Using `and`

```python
print(cpu_usage > 80 and memory_usage > 80)
```

Both comparisons are true, so the result is `True`.

### Using `or`

```python
print(cpu_usage > 80 or memory_usage > 95)
```

The first comparison is true, so the overall result is `True`.

### Using `not`

```python
print(not server_running)
```

The server-running value is `True`. The `not` operator reverses it, producing `False`.

## 3. Practical exercise: infrastructure logical checks

```python
# Infrastructure logical operator checks

cpu_usage = 85
memory_usage = 90
server_running = True

print("CPU and Memory both above 80%:",
      cpu_usage > 80 and memory_usage > 80)

print("CPU or Memory above 80%:",
      cpu_usage > 80 or memory_usage > 80)

print("Server is not running:",
      not server_running)
```

### Verified output

```text
CPU and Memory both above 80%: True
CPU or Memory above 80%: True
Server is not running: False
```

### Explanation

1. **AND:** Both CPU and memory are above 80%, so the result is `True`.
2. **OR:** At least one of the conditions is true (here, both are), so the result is `True`.
3. **NOT:** `server_running` is `True`; reversing it produces `False`.

## 4. Why this matters in cloud infrastructure

Logical operators let automation scripts combine checks. For example, a monitoring rule might check whether CPU and memory are both high, whether CPU or memory is high, or whether a server is not running.

They are commonly used together with comparison operators and conditional statements to decide what an automation script should do.

## Lesson completion

- [x] Understand `and`.
- [x] Understand `or`.
- [x] Understand `not`.
- [x] Apply logical operators to server metrics.
- [x] Run the practical and verify the output.

**Status:** Completed — practical output verified.
