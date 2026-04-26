# Password Manager (Object Pascal - Lazarus)

## Overview

This project is a **GUI-based Password Manager** application developed using **Object Pascal** and the **Lazarus IDE**.

The application allows users to store and manage account credentials (website, username, and password) using a simple and user-friendly interface, with data stored locally in a text file.

---

## Author

**Habiba Abouraya**

---

## Project Objectives

* Build a GUI application using Lazarus
* Implement file input/output for persistent storage
* Allow users to add, delete, and save account data
* Store data locally without a database
* Keep the application simple and beginner-friendly

---

## Technologies Used

* **Language:** Object Pascal
* **IDE:** Lazarus
* **Compiler:** Free Pascal Compiler (FPC)
* **Platform:** Cross-platform (Windows, Linux, macOS)

---

## Application Design

The application uses a single main form (`Form1`) containing:

* Input fields:

  * Website
  * Username
  * Password
* Buttons:

  * Add
  * Delete
  * Save
* ListBox:

  * Displays stored accounts
* Dialog messages for user interaction

---

## File Storage

* Data is stored in a file named:

  ```id="file01"
  accounts.txt
  ```
* Located in the project directory

### Behavior:

* On startup → loads saved accounts into the list
* On save → writes all entries to file
* Uses standard Pascal file handling:

  * `AssignFile`
  * `Reset`
  * `Rewrite`
  * `CloseFile`

---

## Features

* Add new account entries
* Delete selected entries
* Save data to file
* Load data automatically on startup
* Input validation (ensures fields are not empty)

---

## How It Works

1. User enters:

   * Website
   * Username
   * Password

2. Click **Add**:

   * Data is added to the list

3. Click **Save**:

   * All entries are written to `accounts.txt`

4. On restart:

   * Data is reloaded automatically

---

## How to Run

1. Open the project in **Lazarus IDE**
2. Compile the project
3. Run the application
4. Use the GUI to manage accounts

---

## Documentation

See full report here:
[Project Report](docs/report.docx)

---
