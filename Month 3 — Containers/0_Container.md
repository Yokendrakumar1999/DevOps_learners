Month 3 is where students stop just **running software** and start **packaging and shipping applications like real DevOps engineers**.

Containers are not optional in DevOps anymore. If someone doesn’t understand containers, they’re basically not ready for modern infrastructure.

The core tool here is **Docker**.

This month builds from **basic container usage → building images → networking → volumes → multi-container apps → real project**.

---

# Month 3 — Containers (30 Days)

Focus:

* Container fundamentals
* Docker CLI
* Building images
* Docker networking
* Docker volumes
* Docker Compose
* Containerizing real apps

---

# Days 1–5 — Container Fundamentals

Goal: Understand **why containers exist**.

Many beginners make the mistake of learning commands without understanding the problem containers solve.

---

## Problem Before Containers

Traditional deployment:

```
Developer machine
Python 3.9
Node 16
Ubuntu 20

Production server
Python 3.6
Node 12
Ubuntu 18
```

Result:

```
Application breaks
Dependency conflicts
Environment mismatch
```

Containers solve this.

---

## What a Container Is

A container is:

```
Application
+ Runtime
+ Dependencies
+ Libraries
+ OS environment
```

Packaged into **one portable unit**.

Runs anywhere:

```
Laptop
Server
Cloud
CI/CD pipeline
```

---

## Difference: VM vs Container

Virtual Machines:

```
Hardware
↓
Hypervisor
↓
Guest OS
↓
Application
```

Containers:

```
Host OS
↓
Container Runtime
↓
Application + Dependencies
```

Containers are:

* lighter
* faster
* portable

---

## Install Docker

Install **Docker**.

Ubuntu:

```bash
sudo apt update
sudo apt install docker.io
```

Start Docker:

```bash
sudo systemctl start docker
```

Check:

```bash
docker --version
```

---

## First Container

Run nginx container:

```bash
docker run nginx
```

What happens:

1. Docker checks local image
2. If not found → pulls from Docker Hub
3. Creates container
4. Runs nginx server

Stop it:

```
CTRL + C
```

---

## Run Container in Background

```bash
docker run -d nginx
```

Check running containers:

```bash
docker ps
```

---

## Stop Container

```bash
docker stop <container-id>
```

Remove container:

```bash
docker rm <container-id>
```

---

## Pull Image

Download image without running:

```bash
docker pull nginx
```

Images are downloaded from **Docker Hub**.

---

# Days 6–10 — Docker Images

Goal: Learn how applications are **packaged**.

---

## What is a Docker Image

An image is a **blueprint for containers**.

Example:

```
Ubuntu image
Python image
Node image
MyApp image
```

Containers are **instances of images**.

---

## List Images

```bash
docker images
```

---

## Remove Image

```bash
docker rmi image-id
```

---

## Dockerfile

A **Dockerfile** defines how an image is built.

Example project:

```
project/
 ├── app.py
 └── Dockerfile
```

Example Dockerfile:

```
FROM python:3.10

WORKDIR /app

COPY . .

RUN pip install flask

CMD ["python", "app.py"]
```

---

## Build Image

```bash
docker build -t flask-app .
```

Check:

```bash
docker images
```

---

## Run Container

```bash
docker run -p 5000:5000 flask-app
```

---

# Days 11–15 — Docker Networking

Containers communicate through networks.

Example problem:

```
Frontend container
Backend container
Database container
```

They must talk to each other.

---

## List Networks

```bash
docker network ls
```

Default networks:

```
bridge
host
none
```

---

## Create Network

```bash
docker network create my-network
```

Run container inside network:

```bash
docker run -d --network my-network nginx
```

---

## Container Communication

Containers inside the same network can communicate using **container name**.

Example:

```
backend → database
```

No IP needed.

---

# Days 16–20 — Docker Volumes

Problem:

Containers are **ephemeral**.

If container stops → data disappears.

Solution:

**Volumes**.

---

## Create Volume

```bash
docker volume create my-volume
```

Check:

```bash
docker volume ls
```

---

## Use Volume

Example:

```bash
docker run -v my-volume:/data nginx
```

Now data persists.

---

Example with database:

```
Postgres container
Data stored in volume
```

---

# Days 21–25 — Docker Compose

Running multiple containers manually is painful.

Example:

```
frontend
backend
database
redis
```

Starting each container manually is messy.

Solution:

**Docker Compose**

---

## docker-compose.yml

Example:

```yaml
version: '3'

services:

  web:
    image: nginx
    ports:
      - "8080:80"

  redis:
    image: redis
```

Run:

```bash
docker compose up
```

Stop:

```bash
docker compose down
```

Now multiple services run together.

---

# Days 26–30 — Container Project

Students build a **real containerized application**.

Project:

```
Flask App
+ Redis
+ Docker Compose
```

Architecture:

```
Flask Web App
       |
       v
Redis Cache
```

---

## Folder Structure

```
container-project

app.py
requirements.txt
Dockerfile
docker-compose.yml
```

---

## Flask App

Example:

```python
from flask import Flask
import redis

app = Flask(__name__)
cache = redis.Redis(host='redis', port=6379)

@app.route("/")
def hello():
    cache.incr('hits')
    return f"Hello! Visits: {cache.get('hits').decode()}"

app.run(host="0.0.0.0")
```

---

## Dockerfile

```
FROM python:3.9

WORKDIR /app

COPY . .

RUN pip install flask redis

CMD ["python", "app.py"]
```

---

## docker-compose.yml

```
version: "3"

services:

  web:
    build: .
    ports:
      - "5000:5000"
    depends_on:
      - redis

  redis:
    image: redis
```

---

## Run Project

```
docker compose up --build
```

Open browser:

```
http://localhost:5000
```

Each refresh increases counter.

---

# Skills Students Gain in Month 3

By end of month students know:

* Container architecture
* Image building
* Dockerfile writing
* Container networking
* Persistent storage
* Multi-container applications

These are **real DevOps skills used daily in production**.

---

# Brutal Truth for DevOps Students

Most beginners:

* memorize Docker commands
* never build real systems

That’s useless.

A real DevOps engineer must understand:

```
Packaging
Isolation
Networking
Storage
Automation
```
