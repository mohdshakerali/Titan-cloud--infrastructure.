# Python Operators and Comparisons

## Lesson objective

Learn how Python operators perform calculations and compare values. These operations are useful in cloud and infrastructure automation because scripts often calculate resource values and evaluate monitoring thresholds.

## 1. Arithmetic operators

Arithmetic operators perform mathematical calculations.

| Operator | Meaning | Example | Result |
|---|---|---|---:|
| `+` | Addition | `10 + 5` | `15` |
| `-` | Subtraction | `10 - 5` | `5` |
| `*` | Multiplication | `10 * 5` | `50` |
| `/` | Division | `10 / 5` | `2.0` |
| `//` | Floor division | `11 // 5` | `2` |
| `%` | Modulus (remainder) | `11 % 5` | `1` |
| `**` | Exponentiation | `2 ** 3` | `8` |

### Infrastructure example: available storage

```python
total_storage = 100
used_storage = 65

available_storage = total_storage - used_storage

print("Available storage:", available_storage, "GB")
```

Output:

```text
Available storage: 35 GB
```

Here, subtraction calculates the remaining storage capacity.

## 2. Comparison operators

Comparison operators compare two values. A comparison produces a Boolean result: `True` or `False`.

| Operator | Meaning | Example |
|---|---|---|
| `==` | Equal to | `cpu_usage == 85` |
| `!=` | Not equal to | `cpu_usage != 85` |
| `>` | Greater than | `cpu_usage > 80` |
| `<` | Less than | `memory_usage < 80` |
| `>=` | Greater than or equal to | `cpu_usage >= 80` |
| `<=` | Less than or equal to | `memory_usage <= 80` |

Important distinction:
- `=` assigns a value to a variable.
- `==` checks whether two values are equal.

For example, `cpu_usage = 85` assigns 85, while `cpu_usage == 85` checks whether the current value is 85.

## 3. Practical exercise: infrastructure threshold checks

The following exercise checks CPU and memory usage against thresholds.

```python
# Infrastructure threshold checks

cpu_usage = 85
memory_usage = 70

print("CPU above 80%:", cpu_usage > 80)
print("Memory above 80%:", memory_usage > 80)

print("CPU exactly 85%:", cpu_usage == 85)
print("Memory below 80%:", memory_usage < 80)
```

### Verified output

```text
CPU above 80%: True
Memory above 80%: False
CPU exactly 85%: True
Memory below 80%: True
```

### Explanation of the results

1. `cpu_usage > 80` is `True`: CPU usage is 85, which is greater than 80.
2. `memory_usage > 80` is `False`: memory usage is 70, which is not greater than 80.
3. `cpu_usage == 85` is `True`: CPU usage is exactly 85.
4. `memory_usage < 80` is `True`: memory usage is less than 80.

The exercise reassigns `cpu_usage` and `memory_usage` to test values. This means their values become 85 and 70 for the subsequent statements in the script.

## 4. Why this matters in cloud infrastructure

Monitoring and automation scripts compare metrics against defined limits. For example, a script can check whether CPU usage is above a threshold, whether available disk space is below a minimum, or whether a server's status matches an expected value.

These comparisons provide the foundation for conditional logic, which will allow a script to take different actions depending on the result.

## Lesson completion

- [x] Understand arithmetic operators.
- [x] Understand comparison operators.
- [x] Distinguish assignment (`=`) from equality comparison (`==`).
- [x] Run the infrastructure threshold practical.
- [x] Verify the expected Boolean output.

**Status:** Completed — practical output verified.
