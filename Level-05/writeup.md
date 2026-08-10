# 🏴 Bandit Level 5 → Level 6

**Difficulty:** 🟢 Easy
**Category:** Linux File Discovery
**Tools Used:** SSH, Linux Commands
**Status:** ✅ Solved

---

## 🎯 Objective

Retrieve the password for the next level.

The password is stored in a file somewhere under the `inhere` directory with all of the following properties:

* Human-readable
* Exactly **1033 bytes** in size
* Not executable

---

## 📌 Challenge Information

| Parameter         | Value                    |
| ----------------- | ------------------------ |
| Current User      | bandit5                  |
| Password Location | Somewhere under `inhere` |
| File Size         | 1033 bytes               |
| File Type         | Human-readable           |
| Permissions       | Not executable           |

---

## 🔍 Approach

After logging into the `bandit5` account, I navigated to the `inhere` directory.

The directory contained multiple files and subdirectories, so manually checking every file would be inefficient.

Instead, I used the `find` command to search recursively for files matching the required properties:

1. `-type f` → Search only regular files
2. `-size 1033c` → Find files exactly 1033 bytes in size
3. `! -perm /111` → Exclude executable files
4. `-exec file {} +` → Identify the type of the matching files
5. `grep 'text'` → Filter the output for human-readable text files

---

## ⚡ Command Used

```bash
find . -type f -size 1033c ! -perm /111 -exec file {} + | grep 'text'
```

---

### Command Breakdown

| Option            | Description                                     |
| ----------------- | ----------------------------------------------- |
| `find .`          | Searches recursively from the current directory |
| `-type f`         | Searches only regular files                     |
| `-size 1033c`     | Matches files exactly 1033 bytes in size        |
| `! -perm /111`    | Excludes files with executable permissions      |
| `-exec file {} +` | Runs `file` against the matching files          |
| `grep 'text'`     | Filters results containing `text`               |

---

## 🧪 Why This Works

The challenge provides three specific file properties. Instead of opening files one by one, I converted each property into a search condition.

```text
File
 ├── Regular file
 ├── 1033 bytes
 ├── Not executable
 └── Human-readable
```

The `find` command narrowed down the possible files, while `file` helped identify the human-readable file.

Finally, `grep 'text'` filtered the output to make the correct file easier to identify.

---

## 📸 Screenshot

![Bandit Level 5 to Level 6](06.png)

*Using `find` to locate the file matching the required size and permission properties, then identifying the human-readable file.*

---

## 📖 Reading the Password

After identifying the correct file, I used `cat` to display its contents:

```bash
cat ./path/to/file
```

The output contained the password required for **Bandit Level 6**.

---

## ✅ Result

Successfully identified the only file matching all the specified conditions and retrieved the password required to access **Bandit Level 6**.

---

## 🧠 Key Takeaways

* `find` can search files based on multiple properties simultaneously.
* File size can be specified precisely using `-size`.
* File permissions can be used as search criteria.
* The `file` command helps identify the actual type of a file.
* Combining Linux commands using pipes (`|`) makes command-line investigations more efficient.

---

## 🌍 Real-World Relevance

Searching for files based on size, permissions, and type is a common Linux administration and cybersecurity task.

Security professionals may use similar techniques during penetration testing, incident response, and digital forensics to locate suspicious or relevant files among thousands of files on a system.

---

## 🚀 Next Step

Log in to **Bandit Level 6** using the retrieved password and continue the journey through the OverTheWire Bandit labs.

