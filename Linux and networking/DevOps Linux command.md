Month 1 is where most “DevOps learners” either build a real foundation or completely sabotage themselves. If Linux and networking fundamentals are weak, every later tool—Docker, Kubernetes, CI/CD—becomes confusing. So this month should be **hands-on daily practice**, not passive learning.

Primary environment: **Linux**

Use a real Linux VM (recommended: Ubuntu Server).

---

# 1. Setup Your Practice Environment

### Option A (Best)

Install Linux in a VM.

Tools:

* **VirtualBox**
* **Ubuntu**

Steps:

1. Install VirtualBox
2. Download Ubuntu ISO
3. Create VM
4. Allocate

   * 2 CPU
   * 4GB RAM
   * 30GB disk
5. Install Ubuntu server

Verify login.

```bash
whoami
hostname
pwd
```

Example output:

```
yokendra
devops-lab
/home/yokendra
```

---

# 2. Understand the Linux Filesystem

Linux is structured differently than Windows.

Important directories:

| Directory | Purpose                |
| --------- | ---------------------- |
| /         | root filesystem        |
| /home     | user files             |
| /etc      | configuration files    |
| /var      | logs and variable data |
| /bin      | basic commands         |
| /usr      | applications           |
| /tmp      | temporary files        |

Explore them:

```bash
cd /
ls
```

Navigate:

```bash
cd /etc
pwd
ls
```

Explanation:

* `cd` → change directory
* `pwd` → print working directory
* `ls` → list files

---

# 3. File and Directory Operations

Create directories:

```bash
mkdir devops
cd devops
```

Create files:

```bash
touch file1.txt
touch file2.txt
```

Write content:

```bash
echo "hello devops" > file1.txt
```

View file:

```bash
cat file1.txt
```

Copy files:

```bash
cp file1.txt backup.txt
```

Move files:

```bash
mv backup.txt archive.txt
```

Delete:

```bash
rm archive.txt
```

Delete directory:

```bash
rm -r devops
```

---

# 4. File Permissions (Very Important)

Check permissions:

```bash
ls -l
```

Example:

```
-rw-r--r-- 1 user user 120 file1.txt
```

Breakdown:

| Symbol | Meaning |
| ------ | ------- |
| r      | read    |
| w      | write   |
| x      | execute |

Permission groups:

| Section | Meaning       |
| ------- | ------------- |
| owner   | file owner    |
| group   | user group    |
| others  | everyone else |

Change permissions:

```bash
chmod 755 script.sh
```

Meaning:

```
7 = rwx
5 = r-x
5 = r-x
```

Change ownership:

```bash
sudo chown ubuntu file1.txt
```

---

# 5. Process Management

Every running program is a process.

Check running processes:

```bash
ps aux
```

Interactive monitoring:

```bash
top
```

Kill process:

```bash
kill <PID>
```

Example:

```bash
kill 3456
```

Force kill:

```bash
kill -9 3456
```

---

# 6. Package Management

Install software using package managers.

Ubuntu uses:

```bash
apt
```

Update packages:

```bash
sudo apt update
```

Upgrade packages:

```bash
sudo apt upgrade
```

Install software:

```bash
sudo apt install nginx
```

This installs:

**NGINX**

Test:

```bash
curl localhost
```

---

# 7. Service Management

Linux services are controlled by:

**systemd**

Check service:

```bash
systemctl status nginx
```

Start service:

```bash
sudo systemctl start nginx
```

Enable auto start:

```bash
sudo systemctl enable nginx
```

Stop service:

```bash
sudo systemctl stop nginx
```

---

# 8. Networking Basics

Check IP address:

```bash
ip a
```

Test connectivity:

```bash
ping google.com
```

Check open ports:

```bash
netstat -tulnp
```

Useful tools:

* **curl**
* **netstat**
* **ping**

Test HTTP:

```bash
curl http://google.com
```

Check DNS:

```bash
nslookup google.com
```

---

# 9. Log Files (Critical for DevOps)

Logs are stored in:

```
/var/log
```

Example:

```bash
cd /var/log
ls
```

View logs:

```bash
cat syslog
```

Better:

```bash
tail -f syslog
```

Explanation:

```
tail -f → live log monitoring
```

This is used constantly in production.

---

# 10. Cron Jobs (Automation)

Cron runs scheduled tasks.

Edit cron:

```bash
crontab -e
```

Example job:

```
*/5 * * * * echo "hello" >> /tmp/test.log
```

Meaning:

```
Every 5 minutes → write to file
```

Cron format:

```
minute hour day month weekday
```

---

# 11. Bash Scripting Basics

Primary scripting language:

**Bash**

Create script:

```bash
nano script.sh
```

Example script:

```bash
#!/bin/bash

echo "DevOps Practice Script"
date
whoami
```

Make executable:

```bash
chmod +x script.sh
```

Run:

```bash
./script.sh
```

Output example:

```
DevOps Practice Script
Sun Mar 8
ubuntu
```

---

# 12. Simple DevOps Script Project

Create **disk usage alert script**.

```bash
#!/bin/bash

usage=$(df / | grep / | awk '{print $5}' | sed 's/%//')

if [ $usage -gt 70 ]
then
    echo "Disk usage critical: $usage%"
else
    echo "Disk usage normal: $usage%"
fi
```

Run:

```bash
bash disk_check.sh
```

---

# 13. Mini Project (End of Month 1)

Build **basic server monitoring script**.

Script should show:

* CPU usage
* Memory usage
* Disk usage
* Current users

Example:

```bash
#!/bin/bash

echo "Server Health Check"
echo "-------------------"

echo "Uptime:"
uptime

echo "Memory:"
free -m

echo "Disk:"
df -h

echo "Users:"
who
```

Run daily via cron.

---
