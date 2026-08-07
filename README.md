# Dockerized Flask Web Application

## Overview

A simple Flask web application containerized using Docker.

This project demonstrates the process of packaging a Python application into a Docker container and running it locally.

## Application Screenshot

![Dockerized Flask Application](screenshot.png)

## Technologies Used

- Python
- Flask
- Docker
- Linux (WSL 2)

## Project Structure

```text
docker-web-app/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── README.md
└── .gitignore
```

## How to Run

### 1. Build Docker Image

```bash
docker build -t docker-web-app .
```

### 2. Run Docker Container

```bash
docker run -p 5000:5000 docker-web-app
```

### 3. Access Application

Open your browser:

```
http://localhost:5000
```

## What I Learned

- Creating Docker images
- Writing Dockerfiles
- Running Docker containers
- Mapping container ports
- Containerizing a Flask application
- Using Linux (WSL 2) as a development environment



