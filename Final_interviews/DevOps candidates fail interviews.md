Most DevOps candidates fail interviews **not because they don’t know tools**, but because they **can’t explain systems**. Interviewers deliberately ask questions that reveal whether you actually understand infrastructure or just followed tutorials.

Here are **7 questions that regularly break candidates**.

---

# 1. Explain the full flow of a request from browser to container.

Interviewers want a **system-level explanation**, not buzzwords.

Example architecture:

```text
User Browser
   ↓
DNS
   ↓
Load Balancer
   ↓
Application Server
   ↓
Container
   ↓
Database
```

If you're using **Amazon Web Services**, the real answer might include:

* **Amazon Route 53** resolving DNS
* **AWS Application Load Balancer** receiving traffic
* **Amazon EC2** hosting containers
* app running inside Docker

Most candidates **forget DNS or networking layers**.

---

# 2. Your application is suddenly slow. How do you debug it?

Bad answer:

> “Check logs.”

Good answer must include:

1. Check metrics in **Grafana**
2. Investigate CPU/memory via **Prometheus**
3. Analyze logs in **Elasticsearch** or similar
4. Check database queries
5. Check network latency

Interviewers want to see **a structured debugging process**.

---

# 3. What happens if your Terraform state file is deleted?

Most beginners panic here.

Correct explanation with **Terraform**:

State file stores:

* resource IDs
* infrastructure mapping
* dependency graph

If deleted:

* Terraform can’t track resources
* infrastructure drift occurs

Solution:

* restore from backup
* use remote state in **Amazon S3**

---

# 4. Difference between Docker container and virtual machine.

If someone answers “containers are lightweight,” that’s not enough.

Real answer referencing **Docker**:

| Container               | Virtual Machine             |
| ----------------------- | --------------------------- |
| shares host kernel      | separate OS kernel          |
| faster startup          | slower startup              |
| lightweight             | heavier                     |
| ideal for microservices | ideal for full OS isolation |

Most candidates can’t explain **kernel sharing**.

---

# 5. What happens when a Kubernetes pod crashes?

Interviewers want lifecycle understanding.

With **Kubernetes**:

1. Pod fails
2. ReplicaSet detects failure
3. Scheduler launches new pod
4. Service routes traffic to healthy pods

Many candidates don’t understand **controllers and self-healing**.

---

# 6. How do you secure a cloud infrastructure?

Expected topics:

* IAM policies
* network isolation
* secrets management
* container scanning

Example tools:

* **AWS Identity and Access Management** for access control
* **Trivy** for container vulnerability scans
* encrypted storage

Candidates often answer only **“use security groups.”**

---

# 7. What happens during a CI/CD pipeline?

Interviewers want the **complete lifecycle**.

Example with **GitHub Actions**:

```text
Developer push
     ↓
CI pipeline triggers
     ↓
Run tests
     ↓
Build Docker image
     ↓
Push image to registry
     ↓
Deploy to Kubernetes
```

Most candidates forget **testing or artifact storage**.

---

# Brutal Truth

Many DevOps learners know tools like:

* **Terraform**
* **Docker**
* **Kubernetes**

But they **cannot explain how the system actually works**.

Interviewers are not testing if you ran commands.
They’re testing if you understand **infrastructure behavior under failure**.

---