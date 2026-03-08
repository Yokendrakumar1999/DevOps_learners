Below are **20 Git interview questions that DevOps engineers are actually asked in interviews**. Most revolve around **practical workflows**, not theory. The core tool involved is **Git**, often used with platforms like **GitHub** or **GitLab**.

I’ll include **short explanations + example commands**, because interviewers usually expect both.

---

# 1. What is Git?

Git is a **distributed version control system** used to track changes in source code.

Key idea:

* Every developer has a **full copy of the repository history**.

---

# 2. What is the difference between Git and GitHub?

| Tool       | Purpose                            |
| ---------- | ---------------------------------- |
| **Git**    | Version control tool               |
| **GitHub** | Cloud hosting for Git repositories |

Git works locally.
GitHub provides collaboration features.

---

# 3. What is a repository?

A **repository (repo)** is a project folder that contains:

```
source code
.git directory
commit history
```

Create one:

```bash
git init
```

---

# 4. What is a commit?

A **commit** is a snapshot of changes.

Example:

```bash
git commit -m "Added login feature"
```

Each commit has a **unique SHA ID**.

---

# 5. What is the staging area?

Git has three stages:

```
Working directory
↓
Staging area
↓
Repository
```

Commands:

```bash
git add file.txt
git commit
```

The staging area lets you **control what goes into the commit**.

---

# 6. What does `git status` do?

Shows:

* changed files
* staged files
* untracked files

Command:

```bash
git status
```

Used constantly during development.

---

# 7. What is a branch?

A **branch** is a parallel version of the code.

Default branch:

```
main
```

Create branch:

```bash
git branch feature-login
```

Switch branch:

```bash
git checkout feature-login
```

---

# 8. Difference between merge and rebase

Merge:

```
branch history preserved
```

```bash
git merge feature
```

Rebase:

```
linear history
```

```bash
git rebase main
```

Most DevOps teams prefer **clean history using rebase**.

---

# 9. What is a merge conflict?

Occurs when **two branches modify the same line**.

Git shows conflict markers:

```
<<<<<<< HEAD
old code
=======
new code
>>>>>>> branch
```

Resolve manually, then commit.

---

# 10. What does `git clone` do?

Downloads a repository from remote.

Example:

```bash
git clone https://github.com/user/project.git
```

Creates local copy with full history.

---

# 11. Difference between `git pull` and `git fetch`

`git fetch`

```
downloads changes but does not merge
```

`git pull`

```
fetch + merge
```

Commands:

```bash
git fetch origin
git pull origin main
```

---

# 12. What is `.gitignore`?

File that tells Git **which files to ignore**.

Example:

```
node_modules
*.log
.env
```

Important for:

* secrets
* build files
* logs

---

# 13. How do you undo the last commit?

Option 1: keep changes

```bash
git reset --soft HEAD~1
```

Option 2: remove commit and changes

```bash
git reset --hard HEAD~1
```

---

# 14. What is `git stash`?

Temporarily saves uncommitted changes.

Example:

```bash
git stash
```

Restore:

```bash
git stash pop
```

Useful when switching branches.

---

# 15. How do you view commit history?

Command:

```bash
git log
```

Better format:

```bash
git log --oneline
```

Example:

```
a31f92c added monitoring script
9ab3121 initial commit
```

---

# 16. How do you see file changes?

Command:

```bash
git diff
```

Shows changes between commits or working directory.

---

# 17. How do you delete a branch?

Local branch:

```bash
git branch -d feature
```

Remote branch:

```bash
git push origin --delete feature
```

---

# 18. What is a pull request?

A **pull request (PR)** is a request to merge code into another branch.

Common workflow in **GitHub**:

```
create branch
↓
push code
↓
create PR
↓
code review
↓
merge
```

---

# 19. What is Git tagging?

Tags mark important releases.

Example:

```bash
git tag v1.0
```

Used for:

```
software releases
versioning
```

---

# 20. What Git workflow does your team follow?

Common workflows:

1. Git Flow
2. Trunk Based Development
3. Feature Branch Workflow

Most DevOps teams today prefer:

```
Feature branch workflow
+ Pull requests
```

---

# The 7 Git Commands Every DevOps Engineer Must Know

If a candidate cannot confidently use these, they are not ready:

```
git clone
git status
git add
git commit
git push
git pull
git branch
git checkout
```

