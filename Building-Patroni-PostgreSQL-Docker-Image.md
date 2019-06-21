# Backgroud
* Building the Patroni PostgreSQL 10 docker image and push to the hub.docker.com registry for deployment
* Reading:
    * [How to Build Docker Images with Dockerfile](https://linuxize.com/post/how-to-build-docker-images-with-dockerfile/)
    * [Pushing and Pulling to and from Docker Hub](https://ropenscilabs.github.io/r-docker-tutorial/04-Dockerhub.html)
    * [Move Docker images around](https://medium.com/@cnadeau_/move-docker-images-around-e2f5824abc99)

## Requirement
* Require a working Docker server. Please refer [here](https://github.com/khgoh99/Doc/wiki/Docker-Setup) for Docker installation.
* Getting Setup file from Repository,

        git clone Patroni-1.5.6
        cd Justio-Cluster-Server/Patroni-1.5.6

## Building the image
* By default, it will be using PostgreSQL 10. If require other version, please edit Dockerfile.
* To build the image,

        docker build -t patroni-pg10 .

* Once building is done, check the image and get the Image ID

        docker images

## Push the image to hub.docker.com
* Provide a Tag for the image,

        docker tag <image-id> your-hub-username/you-new-image-name:relese-tag

    * example:

            docker tag 123 khgoh/patroni-pg10:latest

* Push your image to your Docker Hub account

        docker push your-hub-username/you-new-image-name:relese-tag

    * example:

            docker push khgoh/patroni-pg10:latest


* Once this is done, your image will be at hub.docker.com public registry.

## Saving/Restore the image
* Saving the image

        docker save <image-name> | gzip > name.tgz

* Restorign the image

        gunzip -c name.tgz | docker load

## Sending the image to another server from the Docker image registry through ssh

        docker save <image-name> | pv -N "Compressing..." | \
        gzip | pv -N "Transfering to docker-machine..." | \
        docker-machine ssh <target-machine-name> 'gunzip | docker load'
