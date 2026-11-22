# Docker and Containers

## What is Docker?
Docker packages an application and its dependencies into a container so it can run consistently across supported environments.

## Main concepts
- Image: Read-only template used to create containers.
- Container: Running or stopped instance of an image.
- Dockerfile: Instructions for building an image.
- Volume: Persistent storage used by containers.
- Docker Compose: Tool for defining and running multi-container applications.
- Registry: Stores and distributes container images.

## Example Dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY app.py .
CMD ["python", "app.py"]

## Common commands
- docker build -t sample-app .
- docker images
- docker run --rm sample-app
- docker ps -a
- docker compose up
- docker compose down

## Practical learning evidence
Built Python application images, ran containers, wrote Dockerfiles, practised Docker Compose with application and database services, and used Docker Scout recommendations.

## Best practices
Use trusted base images, prefer small images, avoid storing secrets in images, scan images for vulnerabilities and keep containers focused on one main responsibility.

## Key takeaway
Containers make application packaging and deployment more consistent and repeatable.
