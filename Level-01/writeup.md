i have completed 1 also 🏴 Bandit Level 1 → Level 2

Difficulty: 🟢 Easy
Category: Linux File Handling
Tools Used: SSH, Linux Commands
Status: ✅ Solved

🎯 Objective

Retrieve the password for the next level. The password is stored in a file named - located in the home directory.

📌 Challenge Information
Parameter	Value
Current User	bandit1
Password Location	File named -
Directory	Home Directory
🔍 Approach

After logging into the bandit1 account, a file named - was found in the home directory.

Normally, the cat command is used to display file contents. However, a filename consisting of only a dash (-) is treated as a special character by many Linux commands. To access the file correctly, the relative path ./ was used to explicitly reference the file in the current directory.

⚡ Commands Used
List Files
ls
Read the Password File
cat ./-
Command Breakdown
Command	Description
ls	Lists files in the current directory
cat	Displays file contents
./-	Refers to the file named - in the current directory
📸 Screenshot

02.png

Reading the contents of the file named - to obtain the next password.

✅ Result

Successfully accessed the file named - and retrieved the password required to log in to Bandit Level 2.

🧠 Key Takeaways
Special characters can affect how commands interpret filenames.
The ./ notation helps reference files in the current directory.
Linux command-line tools may treat - as standard input/output unless specified explicitly.
Understanding file path handling is essential for Linux administration and security work.
🌍 Real-World Relevance

System administrators and security professionals often encounter files with unusual names. Knowing how to safely access such files is important when analyzing systems, reviewing logs, handling malware samples, or conducting forensic investigations.

🚀 Next Step

Use the retrieved password to log in as bandit2 and continue the challenge.
