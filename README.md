# Docker Web Server

## Project Overview

This project demonstrates how to deploy a static website using Docker and Nginx.

The application is containerized using Docker and served through an Nginx web server.

## Technologies Used

- Docker
- Nginx
- HTML
- CSS

## Project Structure

Docker-Web-Server/
│
├── Dockerfile
├── index.html
└── README.md

## Build Docker Image

```bash
docker build -t my-webserver .
```

## Run Docker Container

```bash
docker run -d -p 80:80 --name my-container my-webserver
```

## Access Application

Open:

http://localhost

## Learning Outcomes

- Docker fundamentals
- Docker images
- Docker containers
- Nginx web server
- Container deployment
- Port mapping

## Author

Bharathi Raja