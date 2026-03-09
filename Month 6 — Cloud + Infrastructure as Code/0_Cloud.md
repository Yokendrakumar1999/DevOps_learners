
---

# Month 6 — Cloud + Infrastructure as Code

Pick **ONE cloud only**. Don't try to learn all three.

Best order for DevOps job market:

1. **Amazon Web Services (AWS)** — most demand
2. **Microsoft Azure** — strong in enterprise
3. **Google Cloud Platform** — smaller market

Reality check:
**80% of DevOps jobs still expect AWS knowledge.**

---

# Core Tool

Infrastructure as Code tool:

**Terraform**

You must learn:

* providers
* resources
* variables
* outputs
* modules
* state files
* remote backend
* workspaces

If you skip **state management**, you're not learning Terraform properly.

---

# Cloud Concepts You Actually Need

Not just services — **how networking works in cloud**.

### Compute

Launch virtual machines

AWS example:

* **Amazon EC2**

Learn:

* instance types
* AMIs
* SSH access
* key pairs
* autoscaling basics

---

### Networking

Most beginners completely misunderstand this.

Study:

* **Amazon VPC**
* subnets
* route tables
* internet gateway
* NAT gateway
* private vs public networks
* CIDR blocks

If you don't understand **VPC networking**, Terraform projects will feel like magic copy-paste.

---

### Storage

Use:

* **Amazon S3** (object storage)
* **Amazon EBS** (block storage)

Learn:

* lifecycle policies
* storage classes
* versioning
* mounting disks to EC2

---

### Identity & Access

Use:

* **AWS Identity and Access Management**

Learn:

* users
* roles
* policies
* least privilege principle

This is one of the **most asked DevOps interview topics**.

---

# Terraform Project (Realistic Version)

Your project should build **complete infrastructure**.

Terraform will create:

```
VPC
Public subnet
Private subnet
Internet Gateway
Route Tables
Security Groups
EC2 instance
Application Load Balancer
S3 bucket
```

Then:

```
Docker container deployed on EC2
```

If you skip networking pieces like **subnets and routing**, the project is too basic.

---

# Monitoring (Mandatory)

Most roadmaps add monitoring too late.

You should deploy:

### Metrics collection

**Prometheus**

### Visualization

**Grafana**

Track:

* CPU
* memory
* container metrics
* HTTP request rate
* error rate

Expose metrics from your app.

---

# Real DevOps Version of Your Project

Final architecture should look like this:

```
Terraform
   ↓
AWS Infrastructure
   ↓
VPC
   ├── Public Subnet
   │     └── Load Balancer
   │
   └── Private Subnet
         └── EC2 (Docker container)

Monitoring
   ├── Prometheus
   └── Grafana
```

---

# What Most People Forget (Huge Mistake)

Add **remote Terraform state**:

```
Terraform state → S3 bucket
State lock → DynamoDB
```

Without this, your setup is **not team-ready**.

---

# If You Finish This Properly

You will have **real DevOps portfolio material**.

Your GitHub repo should contain:

```
terraform/
   vpc.tf
   ec2.tf
   alb.tf
   variables.tf
   outputs.tf

docker/
   Dockerfile

monitoring/
   prometheus.yml
   grafana dashboards
```

---

# Brutal Truth

Most people say they "know DevOps" after this stage.

They don't.

They only know **how to run Terraform scripts they copied**.

The real skill is:

* debugging broken infrastructure
* networking troubleshooting
* IAM permission errors
* container failures
* monitoring alerts

That's where engineers get filtered out.

---
