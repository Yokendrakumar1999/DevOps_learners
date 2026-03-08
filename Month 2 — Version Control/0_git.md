Month 2 is about **Version Control**. If students don’t properly understand this, they’ll struggle with collaboration, CI/CD, and deployment pipelines.

The core tool here is **Git** and the most common remote platform is **GitHub** (others include **GitLab** and **Bitbucket**).

Goal of Month 2:
Students should be able to **track code changes, collaborate, and manage branches**.

---

# Days 1–2 — Understanding Version Control

Before tools, understand the problem.

Without version control:

```
project_final.zip
project_final_v2.zip
project_final_latest.zip
```

This is chaos.

Version control solves:

* change tracking
* collaboration
* rollback
* history management

Example concept:

```
v1 → v2 → v3 → v4
```

Each change is recorded.

---

# Day 3 — Install Git

Install **Git** on **Linux**.

```bash
sudo apt update
sudo apt install git
```

Check version:

```bash
git --version
```

Example:

```
git version 2.x.x
```

---

# Day 4 — Git Configuration

Every commit records the author.

Configure identity.

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

Check configuration:

```bash
git config --list
```

---

# Day 5 — Create First Repository

Create project directory.

```bash
mkdir devops-project
cd devops-project
```

Initialize repository.

```bash
git init
```

Git creates hidden folder:

```
.git
```

This stores the entire history.

Check status:

```bash
git status
```

---

# Day 6 — Tracking Files

Create file.

```bash
nano script.sh
```

Example content:

```bash
echo "Hello DevOps"
```

Check Git status:

```bash
git status
```

Output:

```
untracked files
```

Git does not track files automatically.

---

# Day 7 — Staging Files

Add file to staging area.

```bash
git add script.sh
```

Check again:

```bash
git status
```

Now file is **staged**.

Stage everything:

```bash
git add .
```

---

# Day 8 — Commit Changes

Commit saves snapshot of changes.

```bash
git commit -m "Initial commit"
```

Example log:

```
[main] Initial commit
1 file changed
```

Check history:

```bash
git log
```

---

# Day 9 — Modify Files

Edit file.

```bash
nano script.sh
```

Add:

```bash
echo "Automation script"
```

Check changes:

```bash
git status
```

See differences:

```bash
git diff
```

Commit update:

```bash
git add script.sh
git commit -m "Added automation message"
```

---

# Day 10 — Understanding Git History

View commit history.

```bash
git log
```

Compact view:

```bash
git log --oneline
```

Example:

```
a31f92c Added automation message
9ab3121 Initial commit
```

---

# Days 11–13 — Branching

Branches allow parallel development.

Check branches:

```bash
git branch
```

Create branch:

```bash
git branch feature-script
```

Switch branch:

```bash
git checkout feature-script
```

Modern shortcut:

```bash
git checkout -b feature-script
```

---

# Day 14 — Merge Branches

Switch back to main branch.

```bash
git checkout main
```

Merge feature branch.

```bash
git merge feature-script
```

Result:

```
feature changes merged
```

---

# Day 15 — Merge Conflicts

Sometimes two branches edit the same line.

Git shows conflict markers.

Example:

```
<<<<<<< HEAD
current code
=======
new code
>>>>>>> feature
```

Fix manually, then commit.

---

# Day 16–18 — Remote Repositories

Create repository on **GitHub**.

Add remote.

```bash
git remote add origin https://github.com/user/project.git
```

Check remote:

```bash
git remote -v
```

Push code.

```bash
git push origin main
```

---

# Day 19 — Clone Repository

Download existing repository.

```bash
git clone https://github.com/user/project.git
```

Git copies entire history.

---

# Day 20 — Pull Updates

Fetch updates from remote.

```bash
git pull origin main
```

This combines:

```
git fetch
git merge
```

---

# Days 21–25 — Collaboration Workflow

Typical developer workflow:

```
git clone
↓
create branch
↓
make changes
↓
commit
↓
push
↓
create pull request
```

Pull requests are reviewed before merging.

---

# Days 26–30 — DevOps Git Project

Create **automation repository**.

Structure:

```
devops-automation
 ├── scripts
 │   └── backup.sh
 ├── monitoring
 │   └── health_check.sh
 └── README.md
```

Commit structure step-by-step.

```bash
git add .
git commit -m "Added automation scripts"
```

Push to **GitHub**.

---

# Essential Git Commands to Master

```
git init
git status
git add
git commit
git log
git diff
git branch
git checkout
git merge
git clone
git push
git pull
```

