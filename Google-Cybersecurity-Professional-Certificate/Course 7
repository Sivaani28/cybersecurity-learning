# Course 7: Automate Cybersecurity Tasks with Python

## Introduction

Python is a high-level programming language widely used in cybersecurity to automate repetitive tasks, process data, analyze files, and improve efficiency.

Cybersecurity professionals use Python to:
- Automate routine security tasks.
- Analyze logs and other security-related data.
- Identify patterns in text and files.
- Process large amounts of information.
- Develop scripts that support security operations.

## Python Fundamentals

### Data Types

Data types define the kind of value a variable stores.

- `str` – Text values.
- `int` – Whole numbers.
- `float` – Decimal numbers.
- `bool` – Boolean values (`True` or `False`).
- `list` – Ordered, changeable collection of items.
- `tuple` – Ordered, unchangeable collection of items.
- `dict` – Stores data in key-value pairs.

### Variables

Variables store information that can be reused in a program.

```python
username = "analyst"
failed_attempts = 5
is_suspicious = True
```

### Conditional Statements

Conditional statements allow a program to make decisions based on whether a condition is true or false.

- `if` – Executes code when a condition is true.
- `elif` – Checks another condition.
- `else` – Executes when the other conditions are false.

```python
failed_attempts = 5

if failed_attempts > 3:
    print("Review login activity")
else:
    print("No action required")
```

### Iterative Statements

Loops repeat a block of code.

- `for` loop – Iterates over a sequence or collection.
- `while` loop – Repeats while a condition remains true.

```python
for attempt in range(5):
    print("Checking login attempt")
```

Loops are useful when processing multiple log entries, IP addresses, or security events.

## Functions and Code Readability

### Functions

A function is a reusable block of code designed to perform a specific task.

```python
def check_attempts(attempts):
    if attempts > 3:
        return "Review activity"
    return "Normal activity"

print(check_attempts(5))
```

Important concepts:
- **Function definition:** Creating a function using `def`.
- **Function call:** Executing a function.
- **Parameter:** A variable listed in a function definition.
- **Argument:** The actual value passed to a function.
- **Return statement:** Sends a result back from a function.

### Built-in Functions

Python includes functions that perform common operations.

Examples:
- `print()` – Displays output.
- `type()` – Identifies a value's data type.
- `len()` – Returns the number of items.
- `range()` – Generates a sequence of numbers.
- `str()` – Converts a value to a string.
- `int()` – Converts a value to an integer.

### Libraries and Modules

A module is a file containing reusable Python code. A library is a collection of modules that provide additional functionality.

The `import` statement makes modules available in a script.

```python
import re
import os
```

Examples:
- `re` – Supports regular expressions and pattern matching.
- `os` – Provides functions for interacting with the operating system.

### Code Readability

Readable code is easier to understand, maintain, and debug.

Best practices include:
- Use meaningful variable and function names.
- Maintain consistent indentation.
- Add comments when they clarify the code.
- Break complex tasks into smaller functions.
- Follow Python style conventions such as PEP 8.

## Strings, Lists, and Regular Expressions

### Strings

A string is a sequence of characters used to represent text.

```python
message = "Failed login detected"
print(message.upper())
print(message.lower())
```

Useful string methods:
- `.upper()` – Converts text to uppercase.
- `.lower()` – Converts text to lowercase.
- `.strip()` – Removes surrounding whitespace.
- `.replace()` – Replaces specified text.
- `.split()` – Divides a string into a list.

Strings are useful for examining log messages, usernames, IP addresses, and other text-based information.

### Lists

A list stores multiple items in a single variable.

```python
suspicious_ips = ["192.168.1.10", "10.0.0.5", "172.16.0.8"]

for ip in suspicious_ips:
    print(ip)
```

Useful list operations:
- `.append()` – Adds an item.
- `.remove()` – Removes an item.
- `.sort()` – Sorts items.
- `len()` – Counts the items.
- Indexing – Accesses an item using its position.

Lists are useful for storing and processing collections of security data.

### Regular Expressions (Regex)

Regular expressions are patterns used to search, identify, and extract specific information from text.

Python's `re` module supports regular expressions.

```python
import re

log = "Failed login from 192.168.1.10"

ip_address = re.findall(r'\d+\.\d+\.\d+\.\d+', log)

print(ip_address)
```

Common regex functions:
- `re.findall()` – Finds all matches.
- `re.search()` – Searches for the first match.
- `re.match()` – Checks for a match at the beginning of a string.
- `re.sub()` – Replaces matching patterns.

Regex can help security analysts extract IP addresses, timestamps, usernames, and other patterns from logs.

## Python Automation and File Handling

### Automation in Cybersecurity

Automation uses scripts to perform repetitive tasks with minimal manual effort.

Examples include:
- Processing security logs.
- Checking lists of IP addresses.
- Extracting information from files.
- Identifying patterns in security events.
- Updating files based on defined conditions.

Automation improves consistency and saves time, allowing analysts to focus on investigation and decision-making.

### File Handling

Python can open, read, and modify files.

The `open()` function is used to access a file.

```python
with open("log.txt", "r") as file:
    content = file.read()
    print(content)
```

Common file modes:

- `r` – Read an existing file.
- `w` – Write to a file, replacing existing content.
- `a` – Append content to a file.
- `r+` – Read and write to a file.

Using `with` helps ensure that a file is properly closed after the operation.

### Parsing Files

Parsing means examining structured or unstructured data and extracting useful information from it.

A Python script can:
1. Open a file.
2. Read its contents.
3. Separate the information into manageable parts.
4. Search for specific patterns.
5. Process or update the required information.

This is useful when analyzing log files or processing security-related records.

### Algorithms

An algorithm is a sequence of logical steps used to solve a problem or complete a task.

In cybersecurity automation, algorithms can be used to:
- Search for suspicious patterns.
- Filter information from logs.
- Compare data against a list.
- Update files according to specified conditions.

## Debugging Python Code

Debugging is the process of identifying and correcting errors in a program.

Common types of errors:

- **Syntax errors:** Violations of Python's language rules, such as missing punctuation.
- **Runtime errors:** Errors that occur while a program is executing.
- **Logic errors:** The program runs but produces an incorrect result.

Debugging strategies:
- Read error messages carefully.
- Check variable names and data types.
- Review indentation and syntax.
- Test smaller sections of code.
- Use `print()` to inspect variable values.
- Test different inputs and conditions.

## Key Takeaways

- Python is useful for automating repetitive cybersecurity tasks.
- Variables and data types help organize information.
- Conditional statements and loops control program execution.
- Functions make code reusable and organized.
- Strings, lists, and regular expressions help process security-related data.
- File handling allows Python to read, parse, and update files.
- Debugging helps identify and correct programming errors.
- Readable code makes scripts easier to maintain.

## Portfolio Activity

**Update a file through a Python algorithm**

The course includes a practical activity in which Python is used to update a file through an algorithm. This demonstrates how programming can automate file-processing tasks.

**Source:** [Google Cybersecurity Professional Certificate – Course 7](https://www.coursera.org/learn/automate-cybersecurity-tasks-with-python)
