# Backgroud
Setup PgAdmin4 onto the existing Traefik-Consul server. 
Please refer to [this](https://github.com/khgoh99/Doc/wiki/Setting-Up-Docker-Swarm-Cluster-With-Traefik-Consul) to setup the server.

Getting Setup file from Repository,

        git clone Justio-Cluster-Server
        cd Justio-Cluster-Server/Dockerswarm.rock

# Setup PgAdmin
1. Change the setting in pgadmin4.yml which include
    * PgAdmin email address as login username
    * Login password
    * the PgAdmin full hostname

2. Create the directory and label by running,

        chmod +x pgadminsetup.sh && ./pgadminsetup.sh

3. Deploy PgAdmin4

        docker stack deploy -c pgadmin4.yml pgadmin
