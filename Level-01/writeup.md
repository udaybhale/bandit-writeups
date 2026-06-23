# 🏴 Bandit Level 1 → Level 2

**Difficulty:** 🟢 Easy
**Category:** Linux File Handling
**Tools Used:** SSH, Linux Commands
**Status:** ✅ Solved

---

## 🎯 Objective

Retrieve the password for the next level. The password is stored in a file named `-` located in the home directory.

---

## 📌 Challenge Information

| Parameter         | Value          |
| ----------------- | -------------- |
| Current User      | bandit1        |
| Password Location | File named `-` |
| Directory         | Home Directory |

---

## 🔍 Approach

After logging into the `bandit1` account, I listed the files in the home directory and discovered a file named `-`.

In Linux, a dash (`-`) is often interpreted as a special argument by commands. Because of this, attempting to read the file directly may not work as expected.

To access the file correctly, I referenced it using its relative path (`./-`), which tells the shell to treat it as a regular file in the current directory.

---

## ⚡ Commands Used

### List Available Files

```bash
ls
```

### Read the File Contents

```bash
cat ./-
```

---

### Command Breakdown

| Command | Description                                            |
| ------- | ------------------------------------------------------ |
| `ls`    | Lists files in the current directory                   |
| `cat`   | Displays the contents of a file                        |
| `./-`   | References the file named `-` in the current directory |

---

## 📸 Screenshot

![Bandit Level 1 to Level 2](02.png)

*Successfully reading the contents of the file named `-` to obtain the next password.*

---

## ✅ Result

Successfully retrieved the password stored in the file named `-` and used it to access **Bandit Level 2**.

---

## 🧠 Key Takeaways

* Some filenames can contain special characters that affect command behavior.
* The `./` notation can be used to explicitly reference files in the current directory.
* Understanding how Linux interprets command-line arguments is essential for troubleshooting and security work.
* Small details in file naming can have a significant impact when working in the terminal.

---

## 🌍 Real-World Relevance

Security professionals, system administrators, and forensic analysts often encounter files with unusual names. Knowing how to safely access and analyze such files is an important Linux and cybersecurity skill.

---

## 🚀 Next Step

Log in to **Bandit Level 2** using the retrieved password and continue exploring Linux file-handling challenges.
