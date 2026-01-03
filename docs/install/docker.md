# Install Docker

## Table of Contents
- [Install (Ubuntu)](#install-ubuntu)
- [Post-install](#post-install)
- [Service](#service)


## Install (Ubuntu)
- `sudo apt update`
- `sudo apt install -y ca-certificates curl gnupg`
- `sudo install -m 0755 -d /etc/apt/keyrings`
- `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`
- `echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`
- `sudo apt update`
- `sudo apt install -y docker-ce docker-ce-cli containerd.io`

## Post-install
- `sudo usermod -aG docker $USER` : run docker without sudo
- `newgrp docker` : refresh group in session
- `docker run --rm hello-world` : verify install

## Service
- `sudo systemctl enable --now docker`
- `systemctl status docker`
