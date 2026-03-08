Here’s a **realistic 2–3 day DevOps practice project** that freshers can actually build. It combines **Linux + Git + CI/CD** and simulates what DevOps engineers do in real teams.

No fake “hello world”. This mimics a **mini production workflow**.

---

# DevOps Practice Project

## “Auto Deploy Website Using Git + CI/CD”

### Goal

Build a simple website and **automatically deploy it to a Linux server when code is pushed to GitHub**.

Students will learn:

* Git workflow
* Linux server setup
* SSH
* CI/CD automation
* Real deployment process

---

# Architecture

```
Developer Laptop
       |
       | git push
       v
GitHub Repository
       |
       | GitHub Actions (CI/CD)
       v
Linux Server (Ubuntu)
       |
       | deploy files
       v
Nginx Web Server
       |
       v
Website Live
```

---

# Tools Used

* Linux (Ubuntu VM / cloud)
* Git
* GitHub
* GitHub Actions
* Nginx
* SSH
* Bash

---

# Day 1 — Setup Project + Git Workflow

## Step 1 — Create Project Folder

```bash
mkdir devops-demo-project
cd devops-demo-project
```

---

## Step 2 — Create Simple Website

Create HTML file.

```bash
nano index.html
```

Example:

```html
<!DOCTYPE html>
<html>
<head>
<title>DevOps Demo</title>
</head>

<body>
<h1>DevOps CI/CD Project</h1>
<p>Auto deployed using GitHub Actions</p>
</body>

</html>
```

Save.

---

## Step 3 — Initialize Git

```bash
git init
```

Check:

```bash
git status
```

---

## Step 4 — Add Files

```bash
git add .
```

Commit:

```bash
git commit -m "initial commit"
```

---

## Step 5 — Create GitHub Repository

Go to GitHub and create repo:

```
devops-demo-project
```

Then connect local repo.

Example:

```bash
git remote add origin https://github.com/username/devops-demo-project.git
```

Push code:

```bash
git branch -M main
git push -u origin main
```

Now code is in GitHub.

---

# Day 2 — Setup Linux Server + Web Server

Use:

* AWS EC2
* DigitalOcean
* or local VM

Example: Ubuntu server.

---

# Step 1 — SSH into Server

```bash
ssh ubuntu@server-ip
```

---

# Step 2 — Update Server

```bash
sudo apt update
sudo apt upgrade
```

---

# Step 3 — Install Nginx

```bash
sudo apt install nginx
```

Check:

```bash
systemctl status nginx
```

Open browser:

```
http://server-ip
```

You should see **Nginx welcome page**.

---

# Step 4 — Create Deployment Folder

```bash
sudo mkdir -p /var/www/devops-demo
```

Set permissions:

```bash
sudo chown -R ubuntu:ubuntu /var/www/devops-demo
```

---

# Step 5 — Configure Nginx Site

Edit config:

```bash
sudo nano /etc/nginx/sites-available/devops-demo
```

Example config:

```
server {
    listen 80;
    server_name _;

    root /var/www/devops-demo;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

---

Enable site:

```bash
sudo ln -s /etc/nginx/sites-available/devops-demo /etc/nginx/sites-enabled/
```

Restart nginx:

```bash
sudo systemctl restart nginx
```

---

Test deployment manually first.

Copy file:

```bash
cp index.html /var/www/devops-demo/
```

Open browser:

```
http://server-ip
```

Website should appear.

---

# Day 3 — Build CI/CD Pipeline

Now we **automate deployment**.

---

# Step 1 — Create GitHub Actions Folder

Inside project:

```bash
mkdir -p .github/workflows
```

Create file:

```
deploy.yml
```

---

# Step 2 — CI/CD Pipeline

Example pipeline:

```yaml
name: Deploy Website

on:
  push:
    branches:
      - main

jobs:
  deploy:

    runs-on: ubuntu-latest

    steps:

    - name: Checkout code
      uses: actions/checkout@v3

    - name: Deploy to server
      uses: appleboy/scp-action@master
      with:
        host: ${{ secrets.SERVER_IP }}
        username: ubuntu
        key: ${{ secrets.SSH_KEY }}
        source: "index.html"
        target: "/var/www/devops-demo"
```

---

# Step 3 — Setup SSH Key

Generate SSH key locally:

```bash
ssh-keygen
```

Copy public key to server:

```bash
ssh-copy-id ubuntu@server-ip
```

---

# Step 4 — Add GitHub Secrets

Go to repo:

```
Settings → Secrets → Actions
```

Add:

```
SERVER_IP
SSH_KEY
```

---

# Step 5 — Test CI/CD

Modify website:

```html
<h1>Version 2 deployed automatically</h1>
```

Commit:

```bash
git add .
git commit -m "update site"
git push
```

---

# What Happens Now

GitHub automatically:

1. Detects push
2. Runs CI/CD pipeline
3. Connects to server
4. Copies file
5. Updates website

---

# Real DevOps Skills Learned

Students practice:

* Git workflow
* SSH
* Linux server management
* Web server configuration
* CI/CD pipelines
* Infrastructure thinking
* Automation mindset

This is **exactly what DevOps engineers do daily**.

---

# Expected Final Outcome

Students can say in resume:

> Built CI/CD pipeline using GitHub Actions that automatically deploys a website to a Linux server running Nginx.

That is **100x better than saying “I know Git and Linux.”**

