# my-docker-service

sample

## Docker Image

This repository is based on the Docker image: `nginx:latest, node:18-alpine`

## Usage

```bash
docker pull nginx:latest, node:18-alpine
docker build -t my-docker-service .
docker run -p 8080:8080 my-docker-service
```
