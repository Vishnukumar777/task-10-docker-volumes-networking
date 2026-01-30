
# Task 10 – Docker Volumes & Networking

## Objective
The objective of this task is to understand Docker container data persistence using volumes and container-to-container communication using Docker networking.

---

## Tools Used
- Docker
- Linux Shell / Windows Terminal
- Nginx Image
- BusyBox Image

---

## Problem Statement
Docker containers are ephemeral in nature, which means any data stored inside a container is lost when the container is removed.  
To solve this problem, Docker volumes are used to persist data outside the container lifecycle.  
Docker networking is used to enable communication between multiple containers.

---

## Part 1: Docker Volumes

### Step 1: Create Docker Volume
A Docker volume was created using the Docker CLI.

Command:
```bash
docker volume create mydata_volume

Verify Volume Creation
	docker volume ls

Run Container with Volume Attached

An Nginx container was launched with the Docker volume mounted to the Nginx HTML directory.
	"docker run -d \
--name volume-container \
-v mydata_volume:/usr/share/nginx/html \
-p 8080:80 \
nginx"


Store Data Inside Volume

Inside the running container, an HTML file was created in the mounted directory.

"docker exec -it volume-container /bin/sh
cd /usr/share/nginx/html
echo "Docker Volume Data Persisted" > index.html
exit "


Verify Data via Browser

The application was accessed through the browser using:  http://localhost:8080




## Architecture Diagram

The following architecture was implemented in this task:

- Docker volume mounted to Nginx container for persistent storage
- Custom Docker bridge network for container communication

Refer to the architecture diagram in the screenshots folder.
# task-10-docker-volumes-networking
