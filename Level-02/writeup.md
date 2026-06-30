# 🏴 Bandit Level 2 → Level 3

**Difficulty:** 🟢 Easy
**Category:** Linux File Handling
**Tools Used:** SSH, Linux Commands
**Status:** ✅ Solved

---

## 🎯 Objective

Retrieve the password for the next level. The password is stored in a file called `--spaces in this filename--` located in the home directory.

---

## 📌 Challenge Information

| Parameter         | Value                                    |
| ----------------- | ---------------------------------------- |
| Current User      | bandit2                                  |
| Password Location | File named `--spaces in this filename--` |
| Directory         | Home Directory                           |

---

## 🔍 Approach

After logging into the `bandit2` account, I listed the files in the home directory and found a file with spaces in its name.

In Linux, spaces are treated as separators between command arguments. To access a filename containing spaces, the filename must either be enclosed in quotation marks or the spaces must be escaped using a backslash (`\`).

I used quotation marks to read the contents of the file and retrieve the password for the next level.

---

## ⚡ Commands Used

### List Available Files

```bash
ls
```

### Read the File Contents

```bash
cat "--spaces in this filename--"
```

---

### Command Breakdown

| Command                         | Description                                     |
| ------------------------------- | ----------------------------------------------- |
| `ls`                            | Lists files in the current directory            |
| `cat`                           | Displays the contents of a file                 |
| `"--spaces in this filename--"` | Treats the entire filename as a single argument |

---

## 📸 Screenshot

![Bandit Level 2 to Level 3](03.png)

*Successfully reading the contents of the file containing spaces in its filename.*

---

## ✅ Result

Successfully retrieved the password stored in the file `--spaces in this filename--` and used it to access **Bandit Level 3**.

---

## 🧠 Key Takeaways

* Filenames in Linux can contain spaces and special characters.
* Spaces in filenames must be handled carefully using quotes or escape characters.
* Understanding shell parsing behavior is essential when working in Linux environments.
* Small syntax details can significantly affect command execution.

---

## 🌍 Real-World Relevance

System administrators, penetration testers, and security analysts frequently encounter files with unusual naming conventions. Knowing how to properly handle filenames containing spaces is an important Linux and cybersecurity skill that helps avoid errors during system administration and security assessments.

---

## 🚀 Next Step

Log in to **Bandit Level 3** using the retrieved password and continue exploring Linux file handling concepts.

