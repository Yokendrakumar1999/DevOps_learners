Scenario questions are where most candidates crash. The interviewer is testing **how you think under failure**, not whether you memorized commands. Companies like **Amazon**, **Google**, and **Microsoft** love these because they simulate real outages.

Below are **15 scenario-based DevOps interview questions** that regularly eliminate candidates.

---

# 1. Website Suddenly Down

Your application hosted on **Amazon EC2** becomes unreachable.

What would you check first?

Expected troubleshooting flow:

1. Check load balancer health
2. Check instance status
3. Check security groups
4. Verify DNS resolution
5. Inspect logs

Bad candidates jump directly to restarting servers.

---

# 2. High CPU Usage on Server

CPU spikes to 100% on your production instance.

How do you investigate?

Good approach:

* Check metrics in **Prometheus**
* Analyze dashboards in **Grafana**
* Identify processes using `top` or `htop`
* Investigate application logs

Interviewers want **systematic diagnosis**.

---

# 3. Deployment Broke Production

A new deployment via **GitHub Actions** caused errors.

What do you do?

Correct approach:

1. Roll back deployment
2. Identify faulty commit
3. Fix pipeline validation
4. Add automated tests

Good engineers **prioritize restoring service first**.

---

# 4. Terraform Apply Destroyed Infrastructure

Someone ran `terraform apply` and critical resources were deleted using **Terraform**.

How do you recover?

Steps:

* Restore state file
* Re-import resources
* Investigate incorrect configuration
* Implement approval checks

---

# 5. Kubernetes Pod Crash Loop

Your container keeps restarting inside **Kubernetes**.

What do you do?

Troubleshooting:

* `kubectl logs`
* `kubectl describe pod`
* check resource limits
* verify environment variables

CrashLoopBackOff is a very common real-world problem.

---

# 6. Application Slow Under Load

Traffic increased and response times are high.

Possible fixes:

* scale pods in **Kubernetes**
* increase server capacity
* optimize database queries
* add caching

Interviewers expect **scaling strategies**.

---

# 7. CI Pipeline Suddenly Failing

Your pipeline in **GitHub Actions** fails after working for months.

Possible causes:

* dependency updates
* expired credentials
* container registry issues
* permission changes

Good candidates check **logs first**.

---

# 8. Container Works Locally but Not in Production

Your **Docker** container runs locally but fails in production.

Possible causes:

* environment variable mismatch
* missing dependencies
* networking configuration
* wrong image version

---

# 9. Monitoring Shows Memory Leak

Memory usage increases constantly.

How do you confirm?

Steps:

* check metrics in **Prometheus**
* inspect container usage
* analyze application logs
* restart service temporarily

Root cause often lies in the application.

---

# 10. SSL Certificate Expired

Users report HTTPS errors.

What do you do?

Typical fix:

* renew certificate
* update load balancer configuration
* automate renewal

Many companies automate this with **Certbot**.

---

# 11. Traffic Spike (DDoS or Viral Growth)

Traffic suddenly increases 10x.

What actions do you take?

Possible solutions:

* scale infrastructure
* enable rate limiting
* activate CDN
* block malicious traffic

Cloud solutions like **Amazon CloudFront** help absorb spikes.

---

# 12. Database Performance Collapse

Queries become extremely slow.

Troubleshooting:

* analyze slow query logs
* add indexes
* scale database
* check connection pool

Many systems use **Amazon RDS** for managed databases.

---

# 13. Logs Missing During Incident

Monitoring shows errors but logs are missing.

What could be wrong?

Possibilities:

* log pipeline failure
* disk full
* logging agent stopped

Central logging systems often use **Elasticsearch** and **Kibana**.

---

# 14. Infrastructure Drift

Someone manually changed cloud resources outside Terraform.

Problem:

* configuration mismatch
* infrastructure drift

Solution:

* run `terraform plan`
* reapply infrastructure
* restrict manual access

---

# 15. Region Outage

Your cloud region goes down.

What is your disaster recovery plan?

Expected answers:

* multi-region deployment
* backup restore
* DNS failover

Example DNS tool:

* **Amazon Route 53**

---

# Brutal Truth

These questions expose a big weakness.

Many DevOps learners know tools like:

* **Docker**
* **Kubernetes**
* **Terraform**

But when something breaks, they **don’t know how to think through the failure**.

Real DevOps engineers are basically **professional troubleshooters**.

---

