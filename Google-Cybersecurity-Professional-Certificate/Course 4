# Course 4: Tools of the Trade – Linux and SQL

## 1. Operating Systems

An operating system (OS) is system software that manages computer hardware and software resources and provides an environment for applications to run.

Main functions:
- Managing hardware resources.
- Allocating memory and processing power.
- Managing files and storage.
- Controlling running processes.
- Managing users and permissions.
- Providing an interface between users and hardware.

### Relationship Between Hardware, Operating Systems, and Applications

- **Hardware:** Physical components such as the CPU, RAM, keyboard, and storage devices.
- **Operating System:** Manages hardware resources and provides services to applications.
- **Applications:** Software programs that perform specific tasks using operating system resources.

### Common Operating Systems

- Windows
- Linux
- macOS
- Android
- iOS

### User Interfaces

A user interface (UI) allows users to interact with an operating system.

- **GUI (Graphical User Interface):** Allows users to interact through visual elements such as windows, icons, menus, and buttons.
- **CLI (Command-Line Interface):** Allows users to interact with an operating system by entering text-based commands.

A CLI provides direct command-based control and is commonly used by cybersecurity professionals for system administration and automation.

## 2. Linux Operating System

Linux is an open-source operating system widely used in servers, networking, and cybersecurity.

### Linux Architecture

The main components include:

- **Hardware:** Physical components of the computer.
- **Kernel:** The core of the operating system that manages hardware resources, memory, processes, and devices.
- **Shell:** An interface that allows users to communicate with the operating system through commands.
- **System Utilities:** Programs that perform system management and other tasks.
- **Applications:** Software that runs on the operating system.

### Linux Distributions

A Linux distribution (distro) is an operating system built using the Linux kernel along with software, tools, and package management systems.

Common distributions:

- **Ubuntu:** A popular Linux distribution used for general computing and development.
- **Debian:** Known for stability and reliability.
- **Kali Linux:** A Linux distribution designed for cybersecurity and penetration testing.
- **Red Hat Enterprise Linux (RHEL):** An enterprise-focused Linux distribution.

### Linux Shell and Bash

A shell is a command-line interpreter that accepts user commands and communicates with the operating system.

**Bash (Bourne Again Shell)** is a commonly used Linux shell.

It allows users to:
- Navigate directories.
- Manage files.
- Execute programs.
- Manage user permissions.
- Automate tasks through scripts.

## 3. Linux Commands

Linux commands allow users to interact with the operating system through the terminal.

### Navigation Commands

| Command | Purpose |
|---|---|
| `pwd` | Displays the current working directory. |
| `ls` | Lists files and directories. |
| `cd` | Changes the current directory. |
| `cd ..` | Moves to the parent directory. |

### File and Directory Management

| Command | Purpose |
|---|---|
| `mkdir` | Creates a directory. |
| `rmdir` | Removes an empty directory. |
| `touch` | Creates an empty file. |
| `cp` | Copies files or directories. |
| `mv` | Moves or renames files. |
| `rm` | Removes files. |
| `cat` | Displays file contents. |
| `less` | Views file contents one page at a time. |
| `head` | Displays the beginning of a file. |
| `tail` | Displays the end of a file. |

### Searching and Filtering Commands

| Command | Purpose |
|---|---|
| `grep` | Searches for matching text in files. |
| `find` | Searches for files and directories. |

### Other Important Commands

| Command | Purpose |
|---|---|
| `man` | Displays a command's manual page. |
| `whatis` | Provides a short description of a command. |
| `sudo` | Executes a command with elevated privileges. |
| `whoami` | Displays the current username. |
| `useradd` | Creates a user account. |
| `userdel` | Deletes a user account. |
| `chmod` | Changes file and directory permissions. |
| `chown` | Changes file ownership. |

### Input and Output in Bash

Bash supports input, output, and redirection to help users manage command results.

- **Standard Input (stdin):** Data provided to a command.
- **Standard Output (stdout):** Normal output produced by a command.
- **Standard Error (stderr):** Error messages produced by a command.

Important operators:

- `>` redirects output to a file and overwrites existing content.
- `>>` appends output to a file.
- `|` (pipe) sends the output of one command as input to another command.

## 4. Linux File Permissions and User Management

Linux uses permissions to control who can access files and directories and what actions they can perform.

### Three Permission Types

- **Read (r):** Allows users to view file contents.
- **Write (w):** Allows users to modify file contents.
- **Execute (x):** Allows users to execute a file or access a directory.

### Three Permission Categories

- **User (u):** The owner of the file.
- **Group (g):** Users belonging to the file's group.
- **Others (o):** All other users.

### Changing Permissions

The `chmod` command modifies file permissions.

Example:

```bash
chmod 755 filename
```

Numeric permission values:

- Read = 4
- Write = 2
- Execute = 1

For example, `755` means:
- Owner: Read, write, execute (7).
- Group: Read and execute (5).
- Others: Read and execute (5).

### Authentication and Authorization

- **Authentication:** Verifies the identity of a user.
- **Authorization:** Determines what an authenticated user is permitted to access or do.

Linux uses user accounts, groups, passwords, and file permissions to manage access.

## 5. Databases and Relational Databases

A database is an organized collection of information that can be stored, accessed, managed, and retrieved.

A relational database organizes information into tables consisting of rows and columns.

### Important Database Terminology

- **Table:** Stores related information in rows and columns.
- **Row:** Represents an individual record.
- **Column:** Represents a specific attribute or field.
- **Primary Key:** A column or combination of columns that uniquely identifies each record in a table.
- **Foreign Key:** A column that references a key in another table to establish a relationship.
- **Schema:** Describes the structure and organization of a database.

Relational databases allow organizations to store related information across multiple tables and retrieve it efficiently.

## 6. SQL (Structured Query Language)

SQL is a programming language used to communicate with relational databases.

It allows users to retrieve, filter, organize, and manage database information.

### Basic SQL Query

The `SELECT` statement retrieves information from a database.

```sql
SELECT *
FROM employees;
```

- `SELECT` specifies the columns to retrieve.
- `*` selects all columns.
- `FROM` specifies the table.

### Selecting Specific Columns

```sql
SELECT name, department
FROM employees;
```

This retrieves only the name and department columns.

### Filtering Data with WHERE

The `WHERE` clause filters records based on specified conditions.

```sql
SELECT *
FROM employees
WHERE department = 'Security';
```

This retrieves employees belonging to the Security department.

### Comparison Operators

- `=` Equal to
- `!=` Not equal to
- `>` Greater than
- `<` Less than
- `>=` Greater than or equal to
- `<=` Less than or equal to

### Logical Operators

- **AND:** Returns records when all specified conditions are true.
- **OR:** Returns records when at least one specified condition is true.
- **NOT:** Excludes records that match a specified condition.

Example:

```sql
SELECT *
FROM employees
WHERE department = 'Security'
AND status = 'Active';
```

### Additional SQL Filters

- **LIKE:** Searches for a specified pattern.
- **BETWEEN:** Filters values within a specified range.
- **IN:** Matches values against a list of specified values.
- **IS NULL:** Identifies records containing NULL values.

Example:

```sql
SELECT *
FROM employees
WHERE department IN ('Security', 'IT');
```

### Filtering Dates and Numbers

SQL can filter numerical and date-based information using comparison operators and conditions.

Example:

```sql
SELECT *
FROM employees
WHERE hire_date >= '2025-01-01';
```

This retrieves employees hired on or after the specified date.

## 7. SQL Joins

A JOIN combines information from multiple relational database tables using related columns.

Joins allow analysts to retrieve connected information stored in separate tables.

### Types of Joins

- **INNER JOIN:** Returns records that have matching values in both tables.
- **LEFT JOIN:** Returns all records from the left table and matching records from the right table.
- **RIGHT JOIN:** Returns all records from the right table and matching records from the left table.
- **FULL OUTER JOIN:** Returns matching and non-matching records from both tables.

Example:

```sql
SELECT employees.name, departments.department_name
FROM employees
INNER JOIN departments
ON employees.department_id = departments.department_id;
```

This combines employee information with the corresponding department information.

## 8. Applications of Linux and SQL in Cybersecurity

### Linux in Cybersecurity

Linux helps cybersecurity professionals:
- Manage systems and user accounts.
- Examine files and directories.
- Configure file permissions.
- Monitor system activity.
- Execute security-related commands.
- Automate repetitive tasks.

### SQL in Cybersecurity

SQL helps cybersecurity professionals:
- Retrieve information from databases.
- Examine user records.
- Filter relevant security information.
- Investigate stored data.
- Identify specific records during security investigations.
- Combine information from related database tables.

## Key Takeaways

- Operating systems manage hardware, software, memory, and system resources.
- GUI and CLI are two ways of interacting with an operating system.
- Linux is an open-source operating system widely used in cybersecurity.
- Bash allows users to interact with Linux through commands.
- Linux commands help manage files, directories, and user accounts.
- File permissions control access through read, write, and execute permissions.
- Authentication verifies identity, while authorization determines access rights.
- Relational databases organize information into tables, rows, and columns.
- SQL is used to retrieve and filter information from databases.
- SQL operators such as AND, OR, NOT, LIKE, BETWEEN, and IN help filter records.
- SQL JOIN statements combine information from related tables.
