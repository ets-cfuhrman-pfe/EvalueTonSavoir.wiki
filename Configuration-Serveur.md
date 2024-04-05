
## Introduction

We chose to run this application with Docker because it simplifies the process of managing application processes.

## Prerequisites

The STI gave us a server with the folowing specs: 
- Ubuntu 22.04 LTS
- CPU : 4 cores
- RAM : 8 Gb
- HDD : 100 Gb

The STI already did the initial setup of the machine following their standards de mise en place d’un serveur pour assurer la bonne maintenance et sécurité au sein de notre infrastructure. This configuration includes a non-root user.

You will also need a Docker Hub account, or you can just create a PR on the main project and it will be automaticaly deployed.

## Step 1 - installing Docker

Ce connecter avec les creds de l'ETS:
```
ssh <email>@<IP>
```

First, update your existing list of packages:
```
sudo apt update
```

Next, install a few prerequisite packages which let apt use packages over HTTPS:

> [!WARNING]
> This seems to not be working
> Waiting for cache lock: Could not get lock /var/lib/dpkg/lock-frontend. It is held by process 10703 (apt)... 134s
```
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```

Then add the GPG key for the official Docker repository to your system:
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

Add the Docker repository to APT sources:
```
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Update your existing list of packages again for the addition to be recognized:
```
sudo apt update
```

Make sure you are about to install from the Docker repo instead of the default Ubuntu repo:
```
apt-cache policy docker-ce
```

You’ll see output like this, although the version number for Docker may be different:
```
docker-ce:
  Installed: (none)
  Candidate: 5:20.10.14~3-0~ubuntu-jammy
  Version table:
     5:26.0.0-1~ubuntu.22.04~jammy 500
        500 https://download.docker.com/linux/ubuntu jammy/stable amd64 Packages
     5:25.0.5-1~ubuntu.22.04~jammy 500
        500 https://download.docker.com/linux/ubuntu jammy/stable amd64 Packages
...
```

install Docker:

> [!WARNING]
> This seems to not be working
> Waiting for cache lock: Could not get lock /var/lib/dpkg/lock-frontend. It is held by process 10703 (apt)... 134s
```
sudo apt install docker-ce
```

Check that Docker is running:
```
sudo systemctl status docker
```

The output should be similar to the following, showing that the service is active and running:
```
Output
● docker.service - Docker Application Container Engine
     Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
     Active: active (running) since Fri 2022-04-01 21:30:25 UTC; 22s ago
TriggeredBy: ● docker.socket
       Docs: https://docs.docker.com
   Main PID: 7854 (dockerd)
      Tasks: 7
     Memory: 38.3M
        CPU: 340ms
     CGroup: /system.slice/docker.service
             └─7854 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
```

## Step 2 - installing Docker Compose

Create a docker installation directory
```
mkdir -p ~/.docker/cli-plugins/
```

Getting Docker Compose files
```
curl -SL https://github.com/docker/compose/releases/download/v2.26.1/docker-compose-linux-x86_64 -o ~/.docker/cli-plugins/docker-compose
```

Next, set the correct permissions so that the docker compose command is executable:
```
chmod +x ~/.docker/cli-plugins/docker-compose
```

To verify that the installation was successful, you can run:
```
docker-compose --version
```


## Step 3 - Add our project


Start off by creating a new directory in your home folder:
```
mkdir ~/EvalueTonSavoir
```

Then move into the directory:
```
cd ~/EvalueTonSavoir
```

create a `docker-compose.yaml` file
```
touch docker-compose.yaml
```

The folowing content tells docker to go get the script directly from github and execute it. Paste the following in the file.
```
version: "3.8"

services:
  my-service:
    build: https://github.com/louis-antoine-etsmtl/EvalueTonSavoir.git
    ports: 
      - "80:80"
```

Save the file.

With the docker-compose.yml file in place, you can now execute Docker Compose to bring your environment up.
```
docker compose up -d
```

## Conclusion

You now have EvalueTonSavoir running on your server!