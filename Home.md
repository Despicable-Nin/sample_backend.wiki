# How to Manually Create a SQLite Database

This guide explains how to manually create a SQLite database using the SQLite command-line interface (CLI). You can use this database for testing, development, or as a starting point for your project.

## Prerequisites

- **SQLite CLI**:  
  Ensure that the SQLite command-line tool is installed on your system.

  - **Windows**: Download the precompiled binaries from the [SQLite Download Page](https://www.sqlite.org/download.html).
  - **macOS**: SQLite is typically pre-installed. If not, you can install it via Homebrew:
    ```bash
    brew install sqlite
    ```
  - **Linux (Debian/Ubuntu)**:
    ```bash
    sudo apt-get install sqlite3
    ```

## Steps to Create a SQLite Database

1. **Open Your Terminal or Command Prompt**

   Open your command-line interface (Terminal on macOS/Linux or Command Prompt/PowerShell on Windows).

2. **Navigate to Your Desired Directory**

   Change to the directory where you want to create the database file. For example:
   ```bash
   cd /path/to/your/folder
