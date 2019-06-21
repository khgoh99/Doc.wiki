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

Getting Setup file from Repository,

        git clone Justio-Cluster-Server
        cd Justio-Cluster-Server/Dockerswarm.rock

The Setup will auto deploy Docker service listed below,

* Traefik-Consul
* Portainer
* Swarmpit
* PgAdmin 4

# Setup The System
* Go in the directory having the server name 
* Execute the script to start and stop the service

        ./traefik-start.sh
        ./traefik-stop.sh

* If you want to create the setup for different server name, copy one of the server directory and edit the config-* file accordingly