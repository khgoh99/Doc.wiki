# Background
Source:
* [Docker Swarm Rocks](https://dockerswarm.rocks/)
* [Traefik - The Cloud Native Edge Router](https://traefik.io/)
* [Portainer - Docker Web UI](https://www.portainer.io/)

Setup 2 server running Docker Swarm and install with Traefik-Consul as traffic manager and Portiner as docker manager
Please refer to [this](https://github.com/khgoh99/Server-Setup/wiki/Docker-Setup) to setup 2 server,
* Server 1 - manager
* Server 2 - webnode1

Create the overlay network that will be shared with Traefik and the containers that should be accessible from the outside

        docker network create --driver=overlay traefik-public


# Setup Traefik-Consul
1. Download script below,

        wget https://raw.githubusercontent.com/khgoh99/Server-Setup/master/Dockerswarm.rock/config-traefik.sh \
             https://raw.githubusercontent.com/khgoh99/Server-Setup/master/Dockerswarm.rock/traefik.yml

2. Modify the setting and execute the script to export the setting
 
        nano config-traefik.sh
        . config-traefik.sh

3. Deploy the traefik-consul

        docker stack deploy -c traefik.yml traefik-consul

    Source: [Traefik Proxy with HTTPS](https://dockerswarm.rocks/traefik/)

# Setup Portainer Docker Manager UI
 
1. Download script below,

        wget https://raw.githubusercontent.com/khgoh99/Server-Setup/master/Dockerswarm.rock/config-portainer.sh \
             https://raw.githubusercontent.com/khgoh99/Server-Setup/master/Dockerswarm.rock/portainer.yml

2. Modify the setting and execute the script to export the setting
 
        nano config-portainer.sh
        . config-portainer.sh

3. Deploy the Portainer

        docker stack deploy -c portainer.yml portainer

    Source: [Portainer web user interface for your Docker Swarm cluster](https://dockerswarm.rocks/portainer/) 