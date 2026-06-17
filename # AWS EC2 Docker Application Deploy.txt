# AWS EC2 Docker Application Deployment

## Project Overview

This project demonstrates how to deploy a Dockerized Node.js Todo Application on an AWS EC2 Ubuntu instance.

The application was containerized using Docker and deployed manually on AWS EC2. The deployment process included configuring security groups, connecting through SSH, building Docker images, running containers, and validating application accessibility through a public IP address.

---

## Technologies Used

* AWS EC2
* Ubuntu Linux
* Docker
* Git
* GitHub
* Node.js
* Linux Commands

---

## Architecture

Laptop → SSH → AWS EC2 → Docker Container → Node.js Application → Browser

---

## Steps Performed

### 1. Launch EC2 Instance

* Ubuntu Server
* t2.micro
* Security Group configured with:

  * Port 22 (SSH)
  * Port 80 (HTTP)
  * Port 443 (HTTPS)

### 2. Connect to EC2

```bash
ssh -i docker-key.pem ubuntu@<PUBLIC-IP>
```

### 3. Install Docker

```bash
sudo apt update
sudo apt install docker.io -y
```

### 4. Clone Application

```bash
git clone https://github.com/docker/getting-started-app.git
cd getting-started-app
```

### 5. Build Docker Image

```bash
docker build -t myapp .
```

### 6. Run Docker Container

```bash
docker run -d -p 80:3000 --name mycontainer myapp
```

### 7. Verify Deployment

```bash
docker ps
docker logs mycontainer
```

### 8. Access Application

```text
http://<EC2-PUBLIC-IP>
```

---

## Challenges Faced

* SSH key permission issues
* Dockerfile configuration errors
* Missing npm start script
* UUID package compatibility issue
* Container startup troubleshooting

---

## Outcome

Successfully deployed a Dockerized Node.js application on AWS EC2 and accessed it through a public IP address.

---

## Skills Demonstrated

* AWS EC2 Administration
* Linux
* Docker
* Networking
* Troubleshooting
* Application Deployment
* Git & GitHub
