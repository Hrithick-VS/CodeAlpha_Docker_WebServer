
# CodeAlpha Docker Web Server

A custom, responsive website deployed using Nginx inside a Docker container.

Developed as part of the CodeAlpha DevOps Internship.

## Project Overview

This project demonstrates how to containerize and deploy a static website using Docker and Nginx.

The website is packaged into a custom Docker image and served through an Nginx web server.

## Technologies Used

- Docker
- Dockerfile
- Nginx
- HTML5
- CSS3
- Git and GitHub

## Features

- Custom responsive website
- Nginx web server
- Custom Docker image
- Docker container lifecycle management
- Volume mounting
- Container logs and resource monitoring
- Docker HEALTHCHECK

## Project Structure

```text
CodeAlpha_Docker_WebServer/
├── Dockerfile
├── README.md
└── website/
    └── index.html
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Hrithick-VS/CodeAlpha_Docker_WebServer.git
cd CodeAlpha_Docker_WebServer
```

### 2. Build the Docker image

```bash
docker build -t codealpha-webserver:v3 .
```

### 3. Run the container

```bash
docker run -d -p 8080:80 --name codealpha-container codealpha-webserver:v3
```

### 4. Access the website

Open:

http://localhost:8080

## Docker Management Commands

Check running containers:

```bash
docker ps
```

View logs:

```bash
docker logs codealpha-container
```

Monitor resources:

```bash
docker stats codealpha-container
```

Check container health:

```bash
docker inspect --format='{{.State.Health.Status}}' codealpha-container
```

Stop the container:

```bash
docker stop codealpha-container
```

Remove the container:

```bash
docker rm codealpha-container
```

## Learning Outcomes

- Understanding Docker images and containers
- Creating custom Docker images using Dockerfiles
- Deploying websites using Nginx
- Managing container lifecycles
- Monitoring and troubleshooting containers

## Internship

CodeAlpha DevOps Internship – Docker Web Server Project

## Author

Hrithick V S

GitHub: https://github.com/Hrithick-VS
