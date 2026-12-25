# Docker on AWS EC2 (Red Hat Enterprise Linux)

I installed Docker on a Red Hat server in AWS, ran several web servers side by side, and then built, fixed, and deployed my own custom image.

![My web page running from a custom Docker image on AWS EC2](screenshots/01-custom-page-live.png)

## What this project shows

- Installing Docker Engine on RHEL 10
- Running, naming, stopping, and inspecting containers
- Mapping several containers to different ports on one server
- Opening ports with AWS security group rules
- Writing a Dockerfile, then building and versioning an image
- Troubleshooting networking, image, and port problems

## Environment

| Part | Used |
|---|---|
| Cloud server | AWS EC2, us-east-1 (N. Virginia) |
| Operating system | Red Hat Enterprise Linux 10 (kernel `6.12.0-264.20.1.el10_3.x86_64`) |
| Docker | 29.10.2 |
| Local test machine | RHEL 10 virtual machine on Hyper-V |
| Images | `nginx`, `httpd` (Apache 2.4.72), `redis` (8.12.2), Red Hat `ubi9/ubi` |

## How it fits together

```text
Browser
   |
   v
AWS security group      Is this port allowed in?
   |
   v
EC2 server (RHEL 10)    Which container owns this port?
   |
   +-- 80    -> silly_haslett     httpd           port 80 in container
   +-- 8080  -> mysite            nginx           port 80 in container
   +-- 8081  -> clonemysite       nginx           port 80 in container
   +-- 8082  -> jose-site         jose-site:1.1   port 80 in container
   +-- 32768 -> confident_bouman  httpd           port 80 in container
```

Every container listens on port 80 inside its own network. Docker connects each one to a different port on the server, so they don't conflict.

![Five containers running on one EC2 server](screenshots/02-five-containers.png)

## Run it yourself

You need a RHEL server and a user with `sudo` access.

### 1. Install Docker

```bash
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
docker --version
```

### 2. Build the image

Run this from the folder that holds the `Dockerfile` and `index.html`:

```bash
sudo docker build -t jose-site:1.1 .
```

### 3. Start the container

```bash
sudo docker run -d -p 8082:80 --name jose-site jose-site:1.1
curl http://localhost:8082
```

### 4. Open it in a browser

Add an inbound rule to the EC2 security group: Custom TCP, port 8082, source My IP. Then open `http://<EC2_PUBLIC_IP>:8082`.

### Clean up

```bash
sudo docker rm -f jose-site
sudo docker image rm jose-site:1.1
```

## What I did

### Tested Redis locally

I started on a RHEL 10 virtual machine in Hyper-V. I pulled the Redis image, ran it, and confirmed it worked by saving a value and reading it back.

```bash
sudo docker image pull redis
sudo docker container run redis
sudo docker exec busy_einstein redis-cli ping
sudo docker exec busy_einstein redis-cli set project "docker on rhel 10"
sudo docker exec busy_einstein redis-cli get project
```

![Redis answering PONG and returning a saved value](screenshots/03-redis-test.png)

### Ran Apache on EC2

I moved to a Red Hat server on EC2 and ran Apache with `-P`, which let Docker choose the port (32768). I then created a second container on the standard web port and started it by its ID.

```bash
sudo docker container run -P httpd
sudo docker create -p 80:80 httpd
sudo docker container start 2d2e2c257fc8
```

This listing shows containers in the Created, Up, and Exited states:

![Containers in different states](screenshots/04-container-states.png)

### Opened a shell inside a Red Hat container

```bash
sudo docker run -it --name my-ubi registry.access.redhat.com/ubi9/ubi bash
```

![Shell inside a UBI 9 container](screenshots/05-ubi-shell.png)

### Ran two nginx containers from one image

```bash
sudo docker container run -d -p 8080:80 --name mysite nginx
sudo docker container run -d -p 8081:80 --name clonemysite nginx
```

They share an image but are separate containers. A change inside one does not appear in the other.

### Built my own image

```dockerfile
FROM nginx:latest
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

![Building version 1.0](screenshots/06-build-1.0.png)

Version 1.0 had a typo in the HTML `<title>` tag. The page is copied into the image at build time, so I corrected the file, rebuilt it as `1.1`, and deployed that version.

![Version 1.1 running and answering on port 8082](screenshots/07-version-1.1.png)

## Problems I solved

| Problem | Cause | Fix |
|---|---|---|
| `redis ping` failed with "executable file not found" | `docker exec` runs programs inside the container, and the program is named `redis-cli` | Ran `redis-cli ping` |
| The web page would not load at `172.17.0.2`, `172.31.0.38`, or `127.0.0.1` | Those are the container's address, the server's private address, and my own computer | Used the EC2 public IP and the mapped port |
| New ports needed to be reachable from my browser | The AWS security group only lets in ports that have a rule | Added an inbound rule for each port |
| `rhel` and `centos` images could not be pulled | They are not available on Docker Hub under those names | Used Red Hat's UBI image from its own registry |
| "Permission denied" on the Docker socket | My user is not in the `docker` group | Ran the command with `sudo` |
| The custom container could not use port 8080 | `mysite` was already using it | Removed the failed container and used port 8082 |

![Image not found and permission errors](screenshots/08-image-errors.png)

## Security notes

- Redis warned at startup that it had no password. I did not publish its port, so it was not reachable from outside the server.
- Containers here run from official images and Red Hat's own registry.

## What I would improve next

- Limit SSH (port 22) to a single IP address instead of allowing any source
- Pin the nginx version in the Dockerfile instead of using `latest`
- Run the container as a non-root user
- Add HTTPS
- Use a volume so data survives when a container is replaced
- Describe the containers in a Docker Compose file, and the server in Terraform
