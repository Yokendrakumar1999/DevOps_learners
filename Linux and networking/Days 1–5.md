Days **1–5** should focus on mastering **core terminal commands** in **Linux**. The goal is not memorization. The goal is **muscle memory** so you stop thinking about commands and start using them naturally.

Below is a **structured 5-day plan with explanations and exercises**.

---

# Day 1 — Terminal Navigation Basics

First understand **where you are in the system**.

### 1. Print current directory

```bash
pwd
```

Example output

```
/home/ubuntu
```

Explanation
`pwd` = **Print Working Directory**

---

### 2. List files

```bash
ls
```

Shows files in the current directory.

Useful variants:

```bash
ls -l
```

Long format (permissions, size, owner)

```bash
ls -a
```

Shows hidden files.

Example:

```
.bashrc
.profile
documents
notes.txt
```

Hidden files start with `.`

---

### 3. Change directories

```bash
cd /etc
```

Go to system configuration directory.

Check again:

```bash
pwd
```

Return to home directory:

```bash
cd
```

Move up one level:

```bash
cd ..
```

---

### 4. Explore system directories

Practice navigating:

```bash
cd /
ls
```

Then try:

```bash
cd /var
cd /etc
cd /home
```

Goal: **build familiarity with Linux structure.**

---

### Day 1 Exercise

Run these:

```bash
pwd
ls -l
cd /var
ls
cd /etc
pwd
```

---

# Day 2 — File & Directory Management

Now start creating things.

---

### 1. Create directory

```bash
mkdir devops-practice
```

Check:

```bash
ls
```

Enter it:

```bash
cd devops-practice
```

---

### 2. Create files

```bash
touch file1.txt
touch file2.txt
```

Check:

```bash
ls
```

---

### 3. Write content

```bash
echo "hello devops" > file1.txt
```

View file:

```bash
cat file1.txt
```

---

### 4. Copy files

```bash
cp file1.txt backup.txt
```

Verify:

```bash
ls
```

---

### 5. Move or rename

```bash
mv backup.txt archive.txt
```

Rename example:

```bash
mv file2.txt notes.txt
```

---

### 6. Delete files

```bash
rm archive.txt
```

Delete directory:

```bash
rm -r devops-practice
```

---

### Day 2 Exercise

Create this structure:

```
devops
 ├── scripts
 ├── configs
 └── logs
```

Commands:

```bash
mkdir devops
cd devops
mkdir scripts configs logs
```

---

# Day 3 — Viewing and Searching Files

DevOps engineers constantly inspect logs and configs.

---

### 1. View file content

```bash
cat file1.txt
```

Better tool:

```bash
less file1.txt
```

Scroll using arrow keys.

Exit with:

```
q
```

---

### 2. View first lines

```bash
head file1.txt
```

View last lines:

```bash
tail file1.txt
```

Live monitoring:

```bash
tail -f file1.txt
```

Used heavily for logs.

---

### 3. Search text

Command:

```bash
grep hello file1.txt
```

Search entire directory:

```bash
grep -r hello .
```

---

### 4. Find files

```bash
find /home -name file1.txt
```

Find by extension:

```bash
find . -name "*.txt"
```

---

### Day 3 Exercise

Create file:

```bash
nano sample.txt
```

Add text lines.

Then try:

```
head
tail
grep
```

---

# Day 4 — System Information Commands

You must understand **system health**.

---

### 1. Current user

```bash
whoami
```

---

### 2. System uptime

```bash
uptime
```

Example:

```
10:40 up 2 hours, 1 user
```

---

### 3. Disk usage

```bash
df -h
```

Example:

```
Filesystem Size Used Avail Use%
/dev/sda1  40G  15G   23G  40%
```

---

### 4. Directory size

```bash
du -sh *
```

---

### 5. Memory usage

```bash
free -m
```

Example:

```
Total  Used  Free
8000   2000  6000
```

---

### 6. Running processes

```bash
ps aux
```

Better tool:

```bash
top
```

Interactive process viewer.

---

### Day 4 Exercise

Run these:

```bash
whoami
uptime
df -h
free -m
top
```

---

# Day 5 — Permissions & Ownership

This is critical for servers.

---

### 1. View permissions

```bash
ls -l
```

Example:

```
-rw-r--r-- 1 ubuntu ubuntu file1.txt
```

Breakdown:

```
owner group others
```

---

### 2. Change permissions

Command:

```bash
chmod 755 script.sh
```

Meaning:

```
7 = read write execute
5 = read execute
5 = read execute
```

---

### 3. Make script executable

```bash
chmod +x script.sh
```

---

### 4. Change file owner

```bash
sudo chown ubuntu file1.txt
```

---

### 5. Change group

```bash
sudo chgrp devops file1.txt
```

---

### Day 5 Exercise

Create script:

```bash
nano hello.sh
```

Content:

```bash
#!/bin/bash
echo "hello devops"
```

Run:

```
chmod +x hello.sh
./hello.sh
```

---

# Commands You Should Know by Day 5

Core commands:

```
pwd
ls
cd
mkdir
touch
cp
mv
rm
cat
less
head
tail
grep
find
whoami
uptime
df
du
free
ps
top
chmod
chown
```

