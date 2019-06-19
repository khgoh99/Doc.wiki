## Background
* Setting PostgreSQL in Master and Hot-SandBy Mode to provide HA
* Using HAProxy and Etcd by Patroni to manage the Master and Slave
* Will be install under Docker Swarm Cluster

### Source:	
* [Patroni Distribution (base on verion 1.5.6)](https://github.com/zalando/patroni)
* [How to Set Up a Highly Available PostgreSQL Cluster Using Patroni on Ubuntu 16.04](https://www.alibabacloud.com/blog/how-to-set-up-a-highly-available-postgresql-cluster-using-patroni-on-ubuntu-16-04_594477)   
### Requirement
* Docker Image: 
    * khgoh/patroni-pg10, will auto download from hub.docker.com
* [Files](https://github.com/khgoh99/Server-Setup/tree/master/Postgresql-Patroni):
    * docker-stack.yml
    * etcd.env
    * patroni.env  >  patroni.env allow user to define the postgres db login and password. 

* Docker Swarm Server:
    * 2 unit of Ubuntu 18.04LTS VPS install with Docker Swarm server, please refer [here](https://github.com/khgoh99/Server-Setup/wiki/Docker-Setup) for installation instruction
        * Server 1 : Hostname manager
        * Server 2 : Hostname Webnode1
    * Both of the server IP must be static to prevent Docker from losing sync.

### Pre-Setup Requirement

* Create a docker network name "dbsnet"

        docker network create dbsnet --driver=overlay --attachable

* Create the directory structure for keeping persistence data on **both of the Server** 
  
        mkdir -p /data/pgdata/etcd1 /data/pgdata/etcd2

* Change the owner of the directory structure

        chown -R 999:999 /data
	
### Getting the required file
* in the home directory, /home/ubuntu, 

        mkdir pgcluster

        cd pgcluster

* download the setup script

        wget https://raw.githubusercontent.com/khgoh99/Server-Setup/master/Postgresql-Patroni/docker-stack.yml \
        https://raw.githubusercontent.com/khgoh99/Server-Setup/master/Postgresql-Patroni/etcd.env \
        https://raw.githubusercontent.com/khgoh99/Server-Setup/master/Postgresql-Patroni/patroni.env \
        https://raw.githubusercontent.com/khgoh99/Server-Setup/master/Postgresql-Patroni/docker-stack.yml

* change the login username/password in patroni.env

        nano patroni.env

* Start up the cluster

        docker stack deploy -c docker-stack.yml pg

    Once the PostgreSQL cluster is up and running, user can connect to the database using port 5000

## Docker Container Service Allocation

When the Docker Stack started up, it will allocation the container according to below,

	Server Manager -----.----- patroni1
	                    |----- etcd1
	                    '----- etcd2
	                              
	Server Webnode1 ----.--- patroni2
	                    '--- etcd2	                            
	
	Container service haproxy will be auto schedule between the 2 server.

* Some useful command
    * login into the docker

            docker exec -it <docker-ps-id> bash

    * Getting Patroni Controller Status

            docker exec patroni1 patronictl list
            docker exec patroni2 patronictl list		

            docker exec patroni1 etcdctl ls --recursive --sort -p /service/pgcluster
            docker exec patroni2 etcdctl ls --recursive --sort -p /service/pgcluster

            docker exec patroni1 etcdctl member list
            docker exec patroni2 etcdctl member list

		
		