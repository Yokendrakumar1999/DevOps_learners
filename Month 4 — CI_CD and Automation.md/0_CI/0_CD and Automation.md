Month 4 is where DevOps stops being “tools knowledge” and becomes **engineering automation**. If someone learns Linux + Git + Docker but **cannot automate build and deployment**, they are not doing DevOps yet.

This month focuses on **CI/CD pipelines** and automation.

Primary tools used:

* **Jenkins**
* **GitHub Actions**
* **GitLab CI/CD**

Students don’t need to master all three deeply, but they must understand **CI/CD concepts + pipeline design**.

---

# Month 4 — CI/CD and Automation (30 Days)

Goal:

Students learn how to **automatically build, test, and deploy applications**.

Skills developed:

```
CI/CD pipeline design
Build automation
Automated testing
Docker image pipelines
Deployment automation
```

---

# CI/CD Concept First (Critical)

Before tools, students must understand **the workflow**.

Typical DevOps pipeline:

```
Developer writes code
        ↓
Push to Git repository
        ↓
CI pipeline triggers
        ↓
Build application
        ↓
Run tests
        ↓
Build Docker image
        ↓
Push image to registry
        ↓
Deploy application
```

CI/CD means:

```
CI = Continuous Integration
CD = Continuous Delivery / Deployment
```

---

# Month 4 Structure

```
Days 1–5     CI/CD fundamentals
Days 6–10    GitHub Actions pipelines
Days 11–15   Jenkins pipelines
Days 16–20   Build + test automation
Days 21–25   Docker CI/CD pipelines
Days 26–30   Full CI/CD deployment project
```

---

# Days 1–5 — CI/CD Fundamentals

Students learn:

```
CI/CD architecture
Pipeline stages
Build automation
Testing automation
Deployment automation
```

Example pipeline stages:

```
Stage 1 → Checkout code
Stage 2 → Install dependencies
Stage 3 → Run tests
Stage 4 → Build Docker image
Stage 5 → Push image
Stage 6 → Deploy
```

Key concept:

```
Every code push triggers automation
```

---

# Days 6–10 — GitHub Actions Pipelines

Students build pipelines using **GitHub Actions**.

Pipeline file location:

```
.github/workflows/
```

Example pipeline file:

```
ci.yml
```

Example pipeline:

```yaml
name: CI Pipeline

on:
  push:
    branches: [main]

jobs:
  build:

    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Run tests
        run: pytest
```

Students learn:

```
workflow triggers
jobs
steps
actions
```

---

# Days 11–15 — Jenkins Pipelines

Students now learn **traditional CI/CD server** using **Jenkins**.

Install Jenkins:

```
sudo apt install jenkins
```

Jenkins architecture:

```
Jenkins server
       |
       v
Pipeline jobs
       |
       v
Build agents
```

Pipeline defined in **Jenkinsfile**.

Example:

```groovy
pipeline {
  agent any

  stages {

    stage('Build') {
      steps {
        sh 'echo Building project'
      }
    }

    stage('Test') {
      steps {
        sh 'echo Running tests'
      }
    }

  }
}
```

Students learn:

```
Jenkins jobs
Pipeline as code
Stages
Agents
Build triggers
```

---

# Days 16–20 — Build + Test Automation

Students must automate:

```
Dependency installation
Unit testing
Linting
Code quality checks
```

Example pipeline tasks:

```
Install dependencies
Run unit tests
Generate test reports
Fail pipeline on errors
```

Typical tools used:

```
pytest
eslint
maven
gradle
```

Key lesson:

```
Broken code must never reach production
```

---

# Days 21–25 — Docker CI/CD Pipelines

Now combine **containers with CI/CD**.

Pipeline steps:

```
1. Build Docker image
2. Tag image
3. Push to container registry
```

Example pipeline using **GitHub Actions**:

```yaml
name: Docker Build

on:
  push:
    branches: [main]

jobs:
  docker:

    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Build image
        run: docker build -t myapp .

      - name: Push image
        run: docker push username/myapp
```

Students learn:

```
Docker build automation
Image tagging
Registry push
```

Registry example:

**Docker Hub**

---

# Days 26–30 — Full CI/CD Project

Final project combines everything learned.

Architecture:

```
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions Pipeline
    |
    v
Docker Image Build
    |
    v
Docker Registry
    |
    v
Deployment Server
```

Pipeline flow:

```
Code push
↓
Run tests
↓
Build Docker image
↓
Push to registry
↓
Deploy container
```

Example deployment step:

```bash
docker pull username/myapp
docker stop app
docker rm app
docker run -d -p 80:5000 username/myapp
```

Everything automated.

---

# Skills Students Gain After Month 4

If they complete this properly, they understand:

```
CI/CD pipeline design
Automation workflows
Build pipelines
Docker pipelines
Deployment automation
```

At this point students have **real DevOps foundation**.

They can already build systems like:

```
Git → CI pipeline → Docker image → Deployment
```

---

# Brutal Reality

Most beginners say:

```
"I know Jenkins"
"I know GitHub Actions"
```

But cannot answer:

```
How does a pipeline trigger?
How do secrets work?
How do you deploy containers automatically?
```

Tool knowledge without **pipeline architecture understanding is useless**.

---

