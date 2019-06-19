# Background
Create 2 Tomcat Docker instance running behind Traefik reverse proxy server and load balancing each other thus providing HA.
Setup the Docker Swarm Server according to [this](https://github.com/khgoh99/Doc/wiki/Setting-Up-Docker-Swarm-Cluster).

The system require to install unzip,

         apt-get install unzip

Getting Setup file from Repository,

        git clone Justio-Cluster-Server
        cd Justio-Cluster-Server/Tomcat-Docker-Swarm

# Setup Steps
1. Login to the Docker Node that will be running Tomcat Container, create the directory to keep the tomcat app/web pages

        chmod +x tomcatsetup.sh && ./tomcatsetup.sh

2. Unzip the testing page into the web folder for all the server that will be running the tomcat container

        unzip helloworld.war -d /opt/data/tomcat/root

    or

        unzip sample.war -d /opt/data/tomcat/root

    Please remember to delete off the old files/sub-directory in the /opt/data/root before unzip with the latest Wal file.

        rm -r /opt/data/tomcat/root/*

    The tomcat server do not require to restart the you need to update the web content, tomcat will just serve the latest updated web pages in the root directory.

3. Deploy the Tomcat in Docker Swarm

        docker stack deploy -c tomcat-stack.yml tomcat

# Further tomcat customization
* server.xml
    * can be further customize the Tomcat server
    * During container start-up the server.xml will be copy inside the containter
* pre-execute.sh
    * During container start-up, this script will be execute before starting Tomcat.
    * Directory /opt/data/tomcat/run is map to the container /man/run directory.
    * pre-execute.sh can be modify to execute the program in /opt/data/tomcat/run

