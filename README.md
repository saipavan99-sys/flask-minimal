# Flask Minimal – Docker Deployment

## Project Overview

This project demonstrates how to containerize a minimal Python Flask web application using Docker.

The application is based on the open-source `flask-minimal` repository. I created a Dockerfile, built a Docker image, launched a container, and verified the application through a web browser.

## Technologies Used

- Python 3.12
- Flask
- Docker
- Docker Desktop
- Git and GitHub

## Project Structure

```text
flask-minimal/
│
├── Dockerfile
├── app.py
├── requirements.txt
├── README.md
│
├── static/
│   ├── script.js
│   └── style.css
│
└── templates/
    └── index.html
```

## Dockerfile

```dockerfile
# Use official Python base image
FROM python:3.12-slim

# Set working directory
WORKDIR /app

# Copy dependency file
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application files
COPY . .

# Disable Flask debug mode
ENV FLASK_DEBUG=0

# Document application port
EXPOSE 5000

# Start Flask application
CMD ["python", "-m", "flask", "--app", "app", "run", "--host=0.0.0.0", "--port=5000"]
```

## Dockerfile Explanation

| Instruction | Purpose |
|---|---|
| FROM | Uses Python 3.12 slim as the base image |
| WORKDIR | Sets `/app` as the working directory |
| COPY | Copies requirements.txt into the image |
| RUN | Installs Flask dependencies |
| COPY | Copies application source files |
| ENV | Disables Flask debug mode |
| EXPOSE | Documents the application port |
| CMD | Starts the Flask application |

## Build the Docker Image

Run the following command from the project directory:

```bash
docker build -t flask-minimal:1.0 .
```

Verify the image:

```bash
docker images
```

## Run the Docker Container

```bash
docker run -d --name flask-app -p 5000:5000 flask-minimal:1.0
```

## Verify the Container

Check the running container:

```bash
docker ps
```

View application logs:

```bash
docker logs flask-app
```

## Browser Verification

Open the following URL:

```text
http://localhost:5000
```

Expected output:

```text
Hello, Flask!
```

The application was successfully accessed through the browser after running inside the Docker container.

## Useful Docker Commands

```bash
# List Docker images
docker images

# List running containers
docker ps

# List all containers
docker ps -a

# View container logs
docker logs flask-app

# Stop the container
docker stop flask-app

# Start the existing container
docker start flask-app

# Remove the container after stopping it
docker rm flask-app

# Remove the Docker image
docker rmi flask-minimal:1.0
```

## Challenges and Solutions

### 1. Docker command initially unavailable

**Problem:** Docker CLI was not available in the terminal.

**Solution:** Installed Docker Desktop and configured WSL 2 integration.

### 2. Docker Engine not running

**Problem:** Docker initially required WSL configuration.

**Solution:** Installed and configured WSL 2, then started Docker Desktop.

### 3. Flask application accessibility inside Docker

**Problem:** The Flask application must listen on an externally accessible container interface.

**Solution:** Configured Flask to listen on `0.0.0.0` and mapped host port 5000 to container port 5000.

## Result

Successfully completed the Docker containerization process:

- Created a Dockerfile for the Flask application.
- Built the `flask-minimal:1.0` image.
- Started the `flask-app` container.
- Verified container status and application logs.
- Accessed the Flask application through `http://localhost:5000`.

## Learning Outcomes

- Understanding Docker images and containers.
- Writing a Dockerfile.
- Building images using Docker CLI.
- Running containers in detached mode.
- Mapping host and container ports.
- Checking container status and logs.
- Understanding how to package a Flask application for consistent deployment.
