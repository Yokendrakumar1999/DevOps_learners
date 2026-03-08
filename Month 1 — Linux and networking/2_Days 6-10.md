Days **6–10** should move beyond basic commands and focus on **filesystem depth, permissions, users, compression, and text processing** in **Linux**. These are the things DevOps engineers use daily when dealing with servers, logs, and deployments.

---

# Day 6 — Linux Filesystem Deep Dive

Linux has a standardized directory layout.

Important directories you must understand:

| Directory | Purpose                |
| --------- | ---------------------- |
| /         | root of the system     |
| /home     | user directories       |
| /etc      | configuration files    |
| /var      | logs and dynamic data  |
| /bin      | basic system commands  |
| /usr      | installed applications |
| /tmp      | temporary files        |
| /opt      | optional software      |

Explore them.

```bash
cd /
ls
```

Example output

```
bin
boot
dev
etc
home
lib
tmp
usr
var
```

Check configuration files:

```bash
cd /etc
ls
```

Example:

```
passwd
group
ssh
nginx
```

If **NGINX** is installed, its config appears here.

---

### Practice

Navigate through these directories:

```bash
cd /var/log
ls
```

You’ll see system logs.

---

# Day 7 — File Permissions (Advanced)

Permissions control who can access files.

Check permissions:

```bash
ls -l
```

Example:

```
-rw-r--r-- 1 ubuntu ubuntu 120 test.txt
```

Breakdown:

```
-rw-r--r--
│ │  │  │
│ │  │  └ others
│ │  └ group
│ └ owner
└ file type
```

Permission values:

| Number | Meaning |
| ------ | ------- |
| 7      | rwx     |
| 6      | rw-     |
| 5      | r-x     |
| 4      | r--     |

Example:

```bash
chmod 644 file.txt
```

Meaning

```
owner: read write
group: read
others: read
```

---

### Make script executable

```bash
chmod +x deploy.sh
```

Run:

```bash
./deploy.sh
```

---

### Recursive permissions

```bash
chmod -R 755 project
```

Useful when fixing permission issues in deployments.

---

# Day 8 — Users and Groups

Servers have multiple users.

View current user:

```bash
whoami
```

List users:

```bash
cat /etc/passwd
```

Create user:

```bash
sudo adduser devopsuser
```

Switch user:

```bash
su devopsuser
```

Create group:

```bash
sudo groupadd devops
```

Add user to group:

```bash
sudo usermod -aG devops devopsuser
```

Verify groups:

```bash
groups devopsuser
```

Why this matters:

Permissions and user control are critical when running services like **Docker**.

---

# Day 9 — Compression & Archiving

DevOps engineers often compress logs or artifacts.

Common tools:

| Tool | Purpose     |
| ---- | ----------- |
| tar  | archive     |
| gzip | compression |
| zip  | compression |

---

### Create archive

```bash
tar -cvf project.tar project/
```

Explanation

```
c = create
v = verbose
f = file
```

---

### Extract archive

```bash
tar -xvf project.tar
```

---

### Compress archive

```bash
tar -czvf project.tar.gz project/
```

Extract compressed archive

```bash
tar -xzvf project.tar.gz
```

---

### Zip files

```bash
zip logs.zip *.log
```

Unzip:

```bash
unzip logs.zip
```

---

# Day 10 — Text Processing (Very Important)

DevOps work involves processing logs and configs.

Three powerful tools:

* **grep**
* **awk**
* **sed**

---

## grep (search text)

Example file:

```
server.log
```

Search error lines:

```bash
grep error server.log
```

Case insensitive:

```bash
grep -i error server.log
```

Search recursively:

```bash
grep -r error /var/log
```

---

## awk (extract columns)

Example:

```bash
df -h
```

Output:

```
Filesystem Size Used Avail Use%
/dev/sda1 40G 20G 18G 50%
```

Extract usage column:

```bash
df -h | awk '{print $5}'
```

---

## sed (modify text)

Replace word:

```bash
sed 's/error/warning/g' log.txt
```

Explanation

```
s = substitute
g = global
```

---

# Mini Project (End of Day 10)

Create **log analyzer script**.

```bash
nano log_analyzer.sh
```

Script:

```bash
#!/bin/bash

echo "Checking system logs..."

grep -i error /var/log/syslog | wc -l

echo "Recent errors:"
grep -i error /var/log/syslog | tail -5
```

Run:

```bash
chmod +x log_analyzer.sh
./log_analyzer.sh
```

This introduces **real log monitoring**, a daily DevOps task.

---

# Skills You Should Have by Day 10

You should confidently use:

Filesystem
Permissions
Users & groups
Compression
Text processing

Core commands:

```
chmod
chown
adduser
usermod
tar
gzip
zip
grep
awk
sed
```

