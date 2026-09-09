# Docker Commands Cheat Sheet

## 1. Check Docker installation

```bash
docker --version
```
Shows the installed Docker version.

```bash
docker version
```
Displays detailed Docker client and server version information.

```bash
docker info
```
Shows system-wide Docker information such as containers, images, networks, and storage.

## 2. Manage Docker images

```bash
docker pull nginx
```
Downloads an image from Docker Hub.

```bash
docker images
```
Lists all images stored locally.

```bash
docker rmi nginx
```
Removes a Docker image from the local machine.

## 3. Run containers

```bash
docker run nginx
```
Creates and starts a container from the image.

```bash
docker run -d nginx
```
Runs a container in the background (detached mode).

```bash
docker run -p 8080:80 nginx
```
Maps port 8080 on the host to port 80 inside the container.

```bash
docker run --name mynginx -d -p 8080:80 nginx
```
Runs a container with a custom name.

## 4. Check running containers

```bash
docker ps
```
Lists all running containers.

```bash
docker ps -a
```
Lists all containers, including stopped ones.

## 5. Stop, start, and remove containers

```bash
docker stop <container_id>
```
Stops a running container.

```bash
docker start <container_id>
```
Starts a stopped container.

```bash
docker restart <container_id>
```
Restarts a container.

```bash
docker rm <container_id>
```
Deletes a stopped container.

```bash
docker rm -f <container_id>
```
Forces removal of a running container.

## 6. View logs and enter containers

```bash
docker logs <container_id>
```
Shows the logs of a container.

```bash
docker exec -it <container_id> bash
```
Opens an interactive shell inside a running container.

## 7. Build an image from Dockerfile

```bash
docker build -t myapp:1.0 .
```
Builds an image from the current directory using a Dockerfile.

## 8. Docker Compose commands

```bash
docker compose up
```
Starts containers defined in a docker-compose.yml file.

```bash
docker compose down
```
Stops and removes containers defined in the compose file.

## Example workflow

```bash
docker pull mysql
docker run --name mydb -d -p 3306:3306 mysql

docker ps
docker logs mydb
```
This example downloads MySQL, starts it in a container, and shows how to check logs.

## Summary

- `docker pull`: download an image
- `docker run`: create and start a container
- `docker ps`: view running containers
- `docker stop/start/restart`: manage container state
- `docker logs`: inspect container output
- `docker build`: create your own image
- `docker compose`: manage multi-container applications
