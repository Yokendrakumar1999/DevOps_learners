Before touching any CI/CD tool, students must understand **what actually happens inside a CI/CD pipeline**. Most beginners jump straight into **Jenkins** or **GitHub Actions** and copy templates without understanding the workflow. That creates engineers who can run pipelines but cannot design them.

Days **1–5** are about **CI/CD fundamentals + pipeline thinking**.

---

# Month 4 — CI/CD and Automation

# Days 1–5 — CI/CD Fundamentals

Goal:

Students understand:

* CI/CD workflow
* Pipeline stages
* Build automation
* Test automation
* Deployment basics

---

# Day 1 — What CI/CD Actually Means

Most people memorize the definition. That’s useless.

Understand the **development workflow problem first**.

---

## Traditional Development (Without CI)

Typical workflow:

```
Developer writes code
↓
Developer tests locally
↓
Code pushed to repository
↓
Someone manually builds application
↓
Someone manually deploys
```

Problems:

```
Manual steps
Human errors
Slow deployments
Broken builds
```

If 10 developers push code, things break quickly.

---

## CI/CD Workflow

Automation solves the problem.

```
Developer pushes code
↓
CI pipeline starts automatically
↓
Code is built
↓
Tests run
↓
Artifacts created
↓
Application deployed
```

Everything happens **automatically**.

---

## CI vs CD

CI = **Continuous Integration**

```
Code changes automatically built and tested
```

CD = **Continuous Delivery / Deployment**

```
Application automatically deployed
```

Full pipeline example:

```
Code Push
↓
Build
↓
Test
↓
Package
↓
Deploy
```

---

# Day 2 — Understanding Pipelines

A **pipeline** is simply a **series of automated steps**.

Example pipeline structure:

```
Stage 1 → Checkout code
Stage 2 → Install dependencies
Stage 3 → Run tests
Stage 4 → Build application
Stage 5 → Deploy
```

Each stage performs a **specific task**.

---

## Example Pipeline Logic

```
If tests fail
↓
Pipeline stops
↓
Deployment blocked
```

This prevents broken code reaching production.

That is one of the **core DevOps safety mechanisms**.

---

## Pipeline Trigger

Pipelines run when certain events happen.

Common triggers:

```
Code push
Pull request
Scheduled job
Manual trigger
```

Example event:

```
Developer pushes code to main branch
```

Pipeline starts automatically.

---

# Day 3 — Build Automation

“Build” means converting source code into a **runnable artifact**.

Examples:

```
Python → install dependencies
Java → compile .jar file
Node → build production bundle
Docker → build container image
```

Example build process:

```
Install dependencies
↓
Compile code
↓
Generate build artifact
```

Example artifact types:

```
Docker image
Binary file
Jar file
Zip package
```

Build artifacts are what get deployed.

---

# Day 4 — Automated Testing

One of the biggest reasons CI exists is **automated testing**.

If code is not tested automatically, broken code reaches production.

Testing stages include:

```
Unit tests
Integration tests
Static code analysis
Security scanning
```

Example unit test pipeline step:

```
Run pytest
```

If tests fail:

```
Pipeline stops
Deployment blocked
```

This protects the system.

---

# Day 5 — Deployment Basics

Deployment means **moving the application to a server**.

Without automation:

```
Developer logs into server
Pulls code
Runs commands
Restarts service
```

That is fragile and error-prone.

---

## Automated Deployment

Pipeline performs deployment automatically.

Example deployment flow:

```
Pipeline builds Docker image
↓
Push image to registry
↓
Server pulls image
↓
Container restarted
```

Container registries often used:

* **Docker Hub**
* **GitHub Container Registry**

---

# Example End-to-End CI/CD Flow

Full automated system:

```
Developer pushes code
↓
CI pipeline triggered
↓
Install dependencies
↓
Run tests
↓
Build Docker image
↓
Push image to registry
↓
Deployment server pulls image
↓
Application updated
```

Zero manual work.

---

# Mini Practice Exercise (End of Day 5)

Students should simulate a **simple CI/CD pipeline locally**.

Example workflow:

```
Write simple Python app
↓
Create test file
↓
Write script that runs:
    install dependencies
    run tests
    build docker image
```

Example automation script:

```
build.sh
```

```
pip install -r requirements.txt
pytest
docker build -t demo-app .
```

This helps students understand **pipeline logic before tools**.

---

# Skills Students Must Understand After Day 5

If these concepts are not clear, learning CI/CD tools becomes pointless.

Students must understand:

```
CI vs CD
Pipeline stages
Pipeline triggers
Build artifacts
Automated testing
Deployment workflows
```

Tools like **Jenkins** or **GitHub Actions** are simply **automation engines that execute these pipelines**.

---
