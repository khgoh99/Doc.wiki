* Login into the docker

        docker exec -it <docker-ps-id> bash

* Direct execute a program in the docker image

       docker exec <docker-ps-id> <program inside docker image>

* Copy File from/to Docker

       docker cp <docker-ps-id>:/file/path/within/container/src /host/file/dst
       docker cp /host/file/src <docker-ps-id>:/file/path/within/container/dst 

* Deploy/remove a docker swarm YAML

       docker stack deploy -c <file.yml> <name>
       docker stack rm <name>

* Up/Down a docker-composer YAML

       docker-compose -f <file.yml> up -d
       docker-compose -f <file.yml> down

* Check the logs of the service/container

       docker service logs <docker-service-ps-id>
       docker logs <docker-ps-id>

* Check currently running stack/service

       docker stack ls
       docker service ls
       
* Get the status of a stack/service/container

       docker stack ps <docker-stack-ls-id>
       docker service ps <docker-service-ls-id>
       docker ps
       docker ps -a

* List/remove docker image in the local registry

       docker images
       docker images rm <dockar-images-id>

* Build a Dockerfile. Under the directory having the Dockerfile,

       docker build -t <image-name> .

* Scale up/down number of container service

       docker service scale <Service-ID or Name>=<number of container instance>
       E.g. 
         docker service scale abc=4
