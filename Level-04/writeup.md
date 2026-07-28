# 🏴 Bandit Level 4 → Level 5

**Difficulty:** 🟢 Easy
**Category:** Linux File Analysis
**Tools Used:** SSH, Linux Commands
**Status:** ✅ Solved

---

## 🎯 Objective

Retrieve the password for the next level. The password is stored in the **only human-readable file** inside the `inhere` directory.

---

## 📌 Challenge Information

| Parameter         | Value               |
| ----------------- | ------------------- |
| Current User      | bandit4             |
| Password Location | Human-readable file |
| Directory         | `inhere`            |

---

## 🔍 Approach

After logging into the `bandit4` account, I navigated to the `inhere` directory, which contained multiple files with similar names.

Since the challenge specified that the password was stored in the **only human-readable file**, I used the `file` command to inspect the type of every file in the directory.

```bash
file ./*
```

The output displayed the file type for each file, including formats such as **data**, **OpenPGP Secret Key**, **gzip compressed data**, and **ASCII text**.

I identified the file marked as **ASCII text**, which indicated it contained readable content. Finally, I used the `cat` command to display its contents and retrieve the password for the next level.

---

## ⚡ Commands Used

### Navigate to the Directory

```bash
cd inhere
```

### Identify the File Type

```bash
file ./*
```

### Read the Human-Readable File

```bash
cat ./-file07
```

---

### Command Breakdown

| Command         | Description                                      |
| --------------- | ------------------------------------------------ |
| `cd inhere`     | Changes to the `inhere` directory                |
| `file ./*`      | Displays the type of every file in the directory |
| `cat ./-file07` | Reads the contents of the human-readable file    |

> **Note:** Replace `-file07` with the actual filename identified as **ASCII text** if your output differs.

---

## 📸 Screenshot

![Bandit Level 4 to Level 5](05.png)

*Using the `file ./*` command to inspect every file in the `inhere` directory, identifying the only human-readable (ASCII text) file, and reading its contents to retrieve the password.*

---

## ✅ Result

Successfully identified the only human-readable file in the `inhere` directory and retrieved the password required to access **Bandit Level 5**.

---

## 🧠 Key Takeaways

* The `file` command identifies file types based on their contents rather than file extensions.
* Wildcards (`*`) allow commands to analyze multiple files efficiently.
* ASCII text files are human-readable, while binary files require different tools for analysis.
* Identifying file types is a fundamental skill for Linux administration, penetration testing, and digital forensics.

---

## 🌍 Real-World Relevance

During penetration tests, malware analysis, and forensic investigations, security professionals often encounter directories containing numerous unknown files. The `file` utility is a quick and reliable way to determine file types before opening or analyzing them, reducing the risk of misinterpreting binary data and improving investigation efficiency.

---

## 🚀 Next Step

Log in to **Bandit Level 5** using the retrieved password and continue exploring Linux file discovery techniques.

