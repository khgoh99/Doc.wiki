## Backgroud
This setup is based on Ubuntu 18.04 LTS VPS. 

Login into the VPS and 

        sudo su

to go into root user.

Set the local time zone

        timedatectl set-timezone Asia/Kuala_Lumpur

Set the server hostname using command

        hostnamectl set-hostname <hostname>

With the proper hostname, docker will list all the node with their hostname

## Docker Installation Step
1.  Download the [docker-install.sh](https://github.com/khgoh99/Doc/blob/master/docker-install.sh) script and with wget, and execute it.

        wget https://raw.githubusercontent.com/khgoh99/Doc/master/docker-install.sh &&\
        chmod +x docker-install.sh &&\
        ./docker-install.sh

* or install with script by docker

        curl -fsSL https://get.docker.com -o get-docker.sh
        sh get-docker.sh

2.  For Docker swarm mode, install the docker to the other server.

3.  Initialize the docker swarm mode on Server1
    - Using the VM network interface address as advertise address. Normally will be using private IP address to communicate between Docker Swarm node.

            docker swarm init
    - Using the VM Public IP address as advertise address. The IP address must be static to prevent the lost of connectivity between the Docker node.

            docker swarm init --advertise-addr <VPC/Private IP Address> 

        - To get the list of linux server ip address (while in the console), can use command listed below,

                ifconfig
                ip addr

        - Please make sure port below is not blocked by firewall, since Docker traffic will be going through internet public network.
                
                TCP Port 2376 : For secure Docker client communication.
                TCP Port 2377 : For communication between the nodes of a Docker Swarm or cluster. It only needs to be opened on manager nodes.
                TCP and UDP Port 7946 : For communication among nodes (container network discovery).
                TCP Port 4789 : For overlay network traffic (container ingress networking).

            Source: [How to Configure the Linux Firewall for Docker Swarm on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-configure-the-linux-firewall-for-docker-swarm-on-ubuntu-16-04)

4.  Other Docker node/server that wanted to join this Server1 Docker Swarm as Worker mode, just copy the joining command and execute it on the Docker node/server wishing to join.

5.  Other Docker node/server that wanted to join this Server1 as Manager mode, on Server1, execute command below to obtain the joining token

        docker swarm join-token manager

    copy the joining command/token provided, and execute it on the Docker node/server wishing to join.

## Setup NFS4 Client

```
    apt-get update
    apt-get install nfs-common
```
## Add Swap space

```
    fallocate -l 4G /swapfile
    chmod 600 /swapfile
    mkswap /swapfile
    swapon /swapfile
    echo '/swapfile none swap sw 0 0' | tee -a /etc/fstab
    swapon --show
```

### Swap space tuning
* Set swappiness closer to 0
```
    sysctl vm.swappiness=10
    cat /proc/sys/vm/swappiness
    echo 'vm.swappiness=10' | tee -a /etc/sysctl.conf 
```
* Adjusting the Cache Pressure Setting
```
    sysctl vm.vfs_cache_pressure=50
    cat /proc/sys/vm/vfs_cache_pressure
    echo 'vm.vfs_cache_pressure=50' | tee -a /etc/sysctl.conf
```



