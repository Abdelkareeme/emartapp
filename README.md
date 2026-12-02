# eMart — Microservices Deployment with Docker Compose

## Project Overview

This project demonstrates the containerization and deployment of a multi-service e-commerce application using Docker, Docker Compose, and Google Cloud Platform (GCP).

The objective is to gain hands-on experience with containerization, multi-stage Docker builds, cloud deployment, Git version control, and troubleshooting real-world DevOps issues.

## Technologies Used

- Docker
- Docker Compose
- Google Cloud Platform (GCP)
- Linux
- Git and GitHub
- NGINX
- Angular
- Node.js
- Java
- Maven
- Eclipse Temurin

## Application Architecture

The application consists of three custom-built services:

| Service | Technology | Purpose |
|---|---|---|
| client | Angular / NGINX | Frontend application |
| api | Node.js | Backend API |
| webapi | Java / Maven | Java backend service |

Docker Compose manages the application services, container networking, and supporting infrastructure.

## Deployment Instructions

### 1. Clone the repository

```bash
git clone https://github.com/abdelkareeme/emartapp.git
cd emartapp
```

### 2. Build Docker images

```bash
docker compose build
```

### 3. Start the application

```bash
docker compose up -d
```

### 4. Verify running containers

```bash
docker compose ps
```

### 5. Access the application

Open the external IP address of the cloud VM in a web browser using the configured HTTP port.

### 6. Stop the application

```bash
docker compose down
```

## Challenges and Solutions

### Deprecated OpenJDK Docker Image

Problem:

The original `openjdk:8` Docker image was no longer available, causing the Java service build to fail.

Solution:

Replaced
