# 4-scripting

This repository contains two scripts that accept a name as a command-line argument and display a greeting along with the current date and time based on the system's timezone.

## Repository Structure

```
4-scripting/
├── hello.sh
├── hello.py
└── README.md
```

## Bash Script

**File:** `hello.sh`

The Bash script is written in an **interpreted** scripting language and is executed by the Bash shell.

### Run the script

Make the script executable:

```bash
chmod +x hello.sh
```

Execute the script:

```bash
./hello.sh YourName
```

Example:

```bash
./hello.sh Jestin
```

## Python Script

**File:** `hello.py`

The Python script is written in an **interpreted** programming language and is executed by the Python interpreter.

### Run the script

```bash
python3 hello.py YourName
```

Example:

```bash
python3 hello.py Jestin
```

## Sample Output

```
Hello Jestin, right now the time is Tue Jun 30 01:25:54 PM IST 2026
```
