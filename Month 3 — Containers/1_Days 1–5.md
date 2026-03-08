These **first 5 days are critical**. If students don’t understand container fundamentals here, everything later (Compose, Kubernetes, CI/CD) becomes memorization instead of real understanding.

The focus tool for this section is **Docker**.

---

# Month 3 — Containers

# Days 1–5 (Deep Beginner Guide)

Goal:
Understand **containers, Docker architecture, images, and basic container lifecycle**.

---

# Day 1 — Why Containers Exist

Most beginners jump directly to commands. That’s the wrong approach. First understand the **problem containers solved**.

---

## Traditional Deployment Problem

Before containers, software was deployed like this:

```
Developer Laptop
Python 3.10
Node 18
Ubuntu 22

Production Server
Python 3.7
Node 14
Ubuntu 18
```

Result:

```
Application crashes
Library mismatch
Dependency conflicts
```

This is the famous problem:

```
"It works on my machine"
```

---

## Solution: Containers

Containers package everything needed to run an application:

```
Application Code
Runtime
Libraries
Dependencies
System Tools
```

Everything is bundled into **one portable unit**.

Run it anywhere:

```
Laptop
Server
Cloud
CI/CD pipeline
```

---

## Container vs Virtual Machine

### Virtual Machine

```
Hardware
↓
Hypervisor
↓
Guest OS
↓
Application
```

Problems

* heavy
* slow
* large storage

---

### Container

```
Host OS
↓
Container Runtime
↓
Application + dependencies
```

Benefits

* lightweight
* faster
* portable
* efficient

---

## Key Container Concepts

Students must understand these terms:

```
Image
Container
Dockerfile
Registry
Volume
Network
```

Think of it like this:

```
Image = Blueprint
Container = Running instance
```

Example:

```
Ubuntu image
↓
Running container
```

---

# Day 2 — Installing Docker

Install **Docker** on Linux.

Ubuntu example:

```
sudo apt update
sudo apt install docker.io
```

Start service:

```
sudo systemctl start docker
```

Enable auto start:

```
sudo systemctl enable docker
```

Check installation:

```
docker --version
```

---

## Run Docker Without sudo

Add user to docker group:

```
sudo usermod -aG docker $USER
```

Then logout/login.

---

## Verify Docker

Run test container:

```
docker run hello-world
```

What happens internally:

1. Docker checks local image
2. If not found → pulls from **Docker Hub**
3. Creates container
4. Runs it

---

# Day 3 — Running Containers

Now start real containers.

---

## Run Nginx Container

```
docker run nginx
```

This starts a web server.

Stop with:

```
CTRL + C
```

---

## Run in Background

```
docker run -d nginx
```

`-d` = detached mode.

Check running containers:

```
docker ps
```

Example output:

```
CONTAINER ID   IMAGE    STATUS
a23f456        nginx    Up 10 seconds
```

---

## View All Containers

```
docker ps -a
```

Shows stopped containers too.

---

## Stop Container

```
docker stop container_id
```

Example:

```
docker stop a23f456
```

---

## Remove Container

```
docker rm container_id
```

---

# Day 4 — Working with Docker Images

Containers are created from **images**.

Images are templates.

Example images:

```
ubuntu
nginx
redis
mysql
node
python
```

These images come from **Docker Hub**.

---

## Pull Image

Download image:

```
docker pull nginx
```

---

## List Images

```
docker images
```

Example output:

```
REPOSITORY   TAG      SIZE
nginx        latest   142MB
ubuntu       latest   77MB
```

---

## Run Container with Port Mapping

Run nginx with port mapping:

```
docker run -p 8080:80 nginx
```

Explanation:

```
8080 = host port
80 = container port
```

Open browser:

```
http://localhost:8080
```

You will see nginx page.

---

## Remove Image

```
docker rmi image_id
```

Example:

```
docker rmi nginx
```

---

# Day 5 — Container Lifecycle

Students must understand **container states**.

Container lifecycle:

```
Created
Running
Paused
Stopped
Deleted
```

---

## Create Container Without Running

```
docker create nginx
```

---

## Start Container

```
docker start container_id
```

---

## Pause Container

```
docker pause container_id
```

Resume:

```
docker unpause container_id
```

---

## Restart Container

```
docker restart container_id
```

---

## View Logs

```
docker logs container_id
```

Example:

```
docker logs nginx_container
```

Useful for debugging.

---

## Execute Command Inside Container

```
docker exec -it container_id bash
```

Example:

```
docker exec -it nginx_container bash
```

Now you are inside container shell.

---

# Mini Practice Lab (End of Day 5)

Students must complete this small challenge.

---

## Task 1

Run nginx container on port **8081**.

---

## Task 2

Run **two nginx containers** on different ports.

Example idea:

```
localhost:8081
localhost:8082
```

---

## Task 3

Check running containers using:

```
docker ps
```

---

## Task 4

Stop and remove all containers.

---

# What Students Should Know After Day 5

If they cannot do these without Google, they didn’t learn properly.

They must know:

```
docker run
docker ps
docker stop
docker rm
docker pull
docker images
docker exec
docker logs
```

And understand:

```
Image vs Container
Port mapping
Container lifecycle
```
