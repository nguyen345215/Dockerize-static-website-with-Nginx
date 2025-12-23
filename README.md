# Docker Nginx Static Website

## Description
Dockerized a simple HTML website using Nginx and Docker.

## Technologies
- Docker
- Nginx
- HTML

## How to run
```bash
docker build -t devops-nginx-static .
docker run -d -p 8080:80 --name nginx-static devops-nginx-static
