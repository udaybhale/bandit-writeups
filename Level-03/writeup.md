# 🏴 Bandit Level 3 → Level 4

**Difficulty:** 🟢 Easy
**Category:** Linux File Handling
**Tools Used:** SSH, Linux Commands
**Status:** ✅ Solved

---

## 🎯 Objective

Retrieve the password for the next level. The password is stored in a **hidden file** inside the `inhere` directory.

---

## 📌 Challenge Information

| Parameter         | Value       |
| ----------------- | ----------- |
| Current User      | bandit3     |
| Password Location | Hidden file |
| Directory         | `inhere`    |

---

## 🔍 Approach

After logging into the `bandit3` account, I listed the files in the home directory and found a directory named `inhere`.

Navigating into the directory with a normal `ls` command did not display any files because the password was stored in a **hidden file**. In Linux, hidden files begin with a dot (`.`) and are not shown by default.

Using the `-a` option with the `ls` command revealed the hidden file, which I then read using the `cat` command to retrieve the password.

---

## ⚡ Commands Used

### List Available Files

```bash
ls
```

### Navigate to the Directory

```bash
cd inhere
```

### Display Hidden Files

```bash
ls -a
```

### Read the Hidden File

```bash
cat .hidden
```

---

### Command Breakdown

| Command       | Description                                |
| ------------- | ------------------------------------------ |
| `ls`          | Lists files and directories                |
| `cd inhere`   | Changes to the `inhere` directory          |
| `ls -a`       | Displays all files, including hidden files |
| `cat .hidden` | Displays the contents of the hidden file   |

---

## 📸 Screenshot

![Bandit Level 3 to Level 4](04.png)

*Displaying hidden files and reading the password stored in `.hidden`.*

---

## ✅ Result

Successfully located the hidden file inside the `inhere` directory and retrieved the password required to access **Bandit Level 4**.

---

## 🧠 Key Takeaways

* Hidden files in Linux begin with a dot (`.`).
* The `ls -a` command is used to display hidden files and directories.
* Understanding Linux file visibility is essential for navigation and troubleshooting.
* Many configuration files on Linux systems are hidden by default.

---

## 🌍 Real-World Relevance

Hidden files are commonly used to store configuration settings, user preferences, and application data on Linux systems. Security professionals frequently inspect hidden files during system audits, penetration tests, incident response, and forensic investigations.

---

## 🚀 Next Step

Log in to **Bandit Level 4** using the retrieved password and continue exploring Linux file discovery techniques.

