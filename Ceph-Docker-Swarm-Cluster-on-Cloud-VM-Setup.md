## Background

The VPS for Ceph Setup is based on Ubuntu 18.04 LTS. 

Reading Material

- [Docker Swarm with Ceph for cross-server files](https://blog.dataforce.org.uk/2019/02/docker-swarm-with-ceph/)
- [Docker hub Ceph/daemon](https://hub.docker.com/r/ceph/daemon)
- [Intron to Ceph](http://docs.ceph.com/docs/kraken/start/intro/)
- [Deploy CephFS in Docker Swarm](https://github.com/sepich/ceph-swarm)
- [CephFS Manual Deployment](http://docs.ceph.com/docs/mimic/install/manual-deployment/)

VPS Requirement
- Docker in Swarm mode
- 4 VPS each has a minimum 1CPU 2MB of Ram
    - Server 1 (Swarm Manager) - Monitor, Manager, OSD
    - Server 2 (Swarm Manager) - Monitor, MDS, OSD
    - Server 3 (Swarm Manager) - Monitor, MDS, OSD
    - Server 4 (Swarm Worker)  - OSD

    Note:

        Monitors (ceph-mon): As the name suggests a ceph monitor nodes keep an eye on cluster state, OSD Map and Crush map.
        OSD ( Ceph-osd): These are the nodes which are part of cluster and provides data store, data replication and recovery functionalities. OSD also provides information to monitor nodes.
        MDS (Ceph-mds) : It is a ceph meta-data server and stores the meta data of ceph file systems like block storage.
        Ceph Manager (ceph-mgr) : Runs alongside monitor daemons, to provide additional monitoring and interfaces to external monitoring and management systems.
       
## Installation Steps

1.  Follow [this](https://github.com/khgoh99/Server-Setup/wiki/Docker-Setup) script to install Docker on all the server and start the Docker Swarm mode.

2.  Starting the ****Ceph Monitor**** Docker instance on Server-1
    
    - Create the mount directory for the Ceph docker

            mkdir -p /etc/ceph /var/lib/ceph
    
        This is to allow the Docker instance to mount the /etc/ceph and the /var/lib/ceph on to the local host directory.
        Ceph OSD will operate as directory mode and mount the OSD volume under /var/lib/ceph.

        - if the volume is newly created Block Storage, the volume require to be pre-formatted and mounted under /var/lib/ceph directory.

                    mkfs.xfs -f -i size=2048 /dev/sdX
                    echo '/dev/sdX /var/lib/ceph xfs rw,noatime,inode64 0 0' >> /etc/fstab

    - Start up the Ceph Monitor

            docker run -d --net=host --restart always \
            -v /etc/ceph:/etc/ceph \
            -v /var/lib/ceph:/var/lib/ceph/ \
            -e NETWORK_AUTO_DETECT=4\
            --name="ceph-mon" ceph/daemon mon

3.  Once the Ceph Monitor is started up, copy the directory /etc/ceph/* to the other Server-2,3. and start up the Ceph Monitor according to step 2 above.
4.  Start up the ****Ceph Manager**** Docker instance on Server-1 by running code below.

        docker run -d --net=host --privileged=true --pid=host -v /etc/ceph:/etc/ceph -v /var/lib/ceph/:/var/lib/ceph/ --name="ceph-mgr" --restart=always ceph/daemon mgr

5.  Start the ****Ceph OSD**** Docker instance in directory mode on all Server-1,2,3,4.

    - Login to the Ceph Mon docker to obtain the authorization key
        
            docker exec -it ceph-mon ceph auth get client.bootstrap-osd -o /var/lib/ceph/bootstrap-osd/ceph.keyring 

    -  Start the Docker OSD instance

            docker run -d --net=host --privileged=true --pid=host -v /etc/ceph:/etc/ceph -v /var/lib/ceph/:/var/lib/ceph/ -v /dev/:/dev/ -e OSD_TYPE=directory --name="ceph-osd" --restart=always ceph/daemon osd

        the OSD_TYPE is set to directory, the OSD will mount on to /var/lib/ceph/osd for keeping the Ceph volume data. Multiple OSD instance running on a single VM is not recommended. 

6. Once OSD is finished initializing on each node, create ****Ceph MDS**** for each Server 2 and 3,
        
         docker run -d --net=host --name ceph-mds --restart always -v /var/lib/ceph/:/var/lib/ceph/ -v /etc/ceph:/etc/ceph -e CEPHFS_CREATE=1 -e CEPHFS_DATA_POOL_PG=100 -e CEPHFS_METADATA_POOL_PG=100 ceph/daemon mds

    User command _****docker logs -f ceph-osd****_ to determine if the initializing is done or not.

7. Other Setting

    - Set number of copies for each data object

             docker exec -it ceph-osd ceph osd pool set cephfs_data size 2
             docker exec -it ceph-osd ceph osd pool set cephfs_metadata size 2

    - Disable disk scrubbing on VM Disks

             docker exec -it ceph-osd ceph osd set noscrub
             docker exec -it ceph-osd ceph osd set nodeep-scrub
