# Frontend Website Deployment using Docker and Amazon EC2

## Project Overview

This project demonstrates the deployment of a frontend website using Docker and Amazon EC2. The website is developed using HTML, CSS, and JavaScript and is served through an Nginx web server running inside a Docker container.

The source code is maintained in a GitHub repository, allowing easy updates through Git pull and Docker container redeployment.

---

## Technologies Used

### AWS Services

* Amazon EC2

### Tools

* Docker
* Git
* GitHub
* Nginx

### Frontend Technologies

* HTML
* CSS
* JavaScript

---

## Website Features

The website contains the following sections:

### Home

Displays the main landing page and welcome message.

### About

Provides information about the organization.

### Services

Displays available services.

### Contact

Shows contact information.

---

## Project Structure

frontend-docker-ec2/

├── index.html

├── style.css

├── script.js

├── Dockerfile

└── README.md

---

## Dockerfile

```dockerfile
FROM nginx:alpine

COPY . /usr/share/nginx/html

EXPOSE 80
```

## Deployment Steps

### 1. Create GitHub Repository

The project source code was uploaded to GitHub.

### 2. Launch Amazon EC2 Instance

An Ubuntu EC2 instance was launched with:

* SSH (Port 22)
* HTTP (Port 80)

enabled in the security group.

### 3. Install Docker

```bash
sudo apt update
sudo apt install docker.io -y
```

### 4. Clone Repository

```bash
git clone https://github.com/saisathwik970/frontend-docker-ec2.git
```

### 5. Build Docker Image

```bash
docker build -t frontend-website .
```

### 6. Run Docker Container

```bash
docker run -d -p 80:80 --name frontend-container frontend-website
```

### 7. Access Website

The website can be accessed using:

```text
http://EC2-PUBLIC-IP
```

## Updating the Application

After modifying the website:

### Push Changes

```bash
git add .
git commit -m "Updated website"
git push
```

### Pull Latest Changes on EC2

```bash
git pull
```

### Rebuild Docker Image

```bash
docker build -t frontend-website .
```

### Restart Container

```bash
docker stop frontend-container
docker rm frontend-container

docker run -d -p 80:80 --name frontend-container frontend-website
```

The updated website becomes available immediately.

---

## Docker Management Commands

### View Running Containers

```bash
docker ps
```

### Stop Container

```bash
docker stop frontend-container
```

### Start Container

```bash
docker start frontend-container
```

### Restart Container

```bash
docker restart frontend-container
```

### Remove Container

```bash
docker rm frontend-container
```

### View Logs

```bash
docker logs frontend-container
```

---

## Architecture Diagram

Developer

↓

GitHub Repository

↓

Amazon EC2

↓

Docker Container

↓

Nginx

↓

Frontend Website

---

## Learning Outcomes

* Create and manage Git repositories.
* Containerize frontend applications using Docker.
* Deploy Docker containers on Amazon EC2.
* Serve websites using Nginx.
* Update applications using Git pull.
* Rebuild and redeploy Docker containers.
* Understand container-based deployment workflows.

---

## Author

Mavuduru Sai Sathwik

B.Tech (ECE)

Aditya Institute of Technology and Management (AITAM)
