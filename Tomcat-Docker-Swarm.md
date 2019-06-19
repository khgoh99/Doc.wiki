# Background
Create 2 Tomcat Docker instance running behind Traefik reverse proxy server and load balancing each other thus providing HA.
Setup the Docker Swarm Server according to {this](https://github.com/khgoh99/Server-Setup/wiki/Setting-Up-Docker-Swarm-Cluster).

The system require to install unzip,

         apt-get install unzip


# Setup Steps
1. Download yml script file

        wget https://raw.githubusercontent.com/khgoh99/Server-Setup/master/Tomcat%20Docker%20Swarm/tomcat-stack.yml

2. Download testing pages tomcat wal file

        wget https://github.com/khgoh99/Server-Setup/raw/master/Tomcat%20Docker%20Swarm/helloworld.war
        wget https://github.com/khgoh99/Server-Setup/raw/master/Tomcat%20Docker%20Swarm/sample.war


4. We will need to add the label on each Docker Node that going to host the Tomcat Container since the Container require a persistence volume to keep the Wal file.

        export NODE_ID=$(docker info -f '{{.Swarm.NodeID}}')
        docker node update --label-add tomcat.tomcat-data=true $NODE_ID

5. Create the directory to keep the tomcat app/web pages

        mkdir -p /opt/data/tomcat/root

6. Unzip the testing page into the web folder for both of the server (manager and webnode1)

        unzip helloworld.war -d /opt/data/tomcat/root

    or

        unzip sample.war -d /opt/data/tomcat/root

    Please remember to delete off the old files/sub-directory in the /opt/data/root before unzip with the latest Wal file.

        rm -r /opt/data/tomcat/root/*

    The tomcat server do not require to restart the you need to update the web content, tomcat will just serve the latest updated web pages in the root directory.

7. Deploy the Tomcat in Docker Swarm

        docker stack deploy -c tomcat-stack.yml tomcat

