# 🏴 Bandit Level 0 → Level 1

**Difficulty:** 🟢 Easy
**Category:** SSH / Linux Basics
**Tools Used:** SSH
**Status:** ✅ Solved

---

## 🎯 Objective

Connect to the Bandit server using SSH and gain access to the `bandit0` account.

---

## 📌 Challenge Information

| Parameter | Value                       |
| --------- | --------------------------- |
| Host      | bandit.labs.overthewire.org |
| Port      | 2220                        |
| Username  | bandit0                     |

---

## 🔍 Approach

The challenge provided SSH credentials and a target host. The objective was to establish a secure remote connection using the SSH protocol and access the Bandit environment.

---

## ⚡ Command Used

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

### Command Breakdown

| Option                      | Description         |
| --------------------------- | ------------------- |
| ssh                         | Secure Shell client |
| bandit0                     | Username            |
| bandit.labs.overthewire.org | Target host         |
| -p 2220                     | Custom SSH port     |

---

## 📸 Screenshot

![SSH Login](01-ssh-login.png)

*Successful SSH authentication to the Bandit0 account.*

---

## ✅ Result

Successfully connected to the remote server and obtained shell access to the `bandit0` account.

---

## 🧠 Key Takeaways

* Understanding SSH remote connections
* Using custom service ports
* Basic Linux shell access
* Secure remote authentication

---

## 🌍 Real-World Relevance

SSH is one of the most widely used protocols for secure remote administration. It is commonly used by Linux administrators, cloud engineers, and cybersecurity professionals to manage systems remotely.

---

## 🚀 Next Step

Locate and retrieve the password required to access the next Bandit level.
