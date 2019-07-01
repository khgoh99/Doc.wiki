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

2.  Starting the ****Ceph Monitor**** Docker instance on Server-1. Command below will start up the Ceph monitor node

           docker run -d --net=host \
           -v /etc/ceph:/etc/ceph \
           -v /var/lib/ceph:/var/lib/ceph/ \
           -e NETWORK_AUTO_DETECT=4 \
           --name="ceph-mon" ceph/daemon mon

3.  Starting the Manager Node

            docker run -d --net=host --privileged=true --pid=host \
            -v /etc/ceph:/etc/ceph -v /var/lib/ceph:/var/lib/ceph/ \
            --name="ceph-mgr" --restart=always ceph/daemon mgr
 
4.  Getting the OSD keyring through the monitor node  
        
            docker exec -it ceph-mon ceph auth get client.bootstrap-osd -o \
            /var/lib/ceph/bootstrap-osd/ceph.keyring 

            
    - Once got the ceph.keyring, we need to duplicate the directory /etc/ceph and /var/lib/ceph into the next server that going to run ceph. This will allow the other ceph server to join with this Ceph server cluster.

5.  Setting up the storage device manually. Our block storage device is mounted on /dev/xvdf (as of date 01/July/2019, the auto volume preparation is broken, we will use manual volume preparation at the moment)

    - Clear/Zap the block storage/drive device

                docker run --rm --privileged=true \
                -v /etc/ceph:/etc/ceph -v /var/lib/ceph:/var/lib/ceph/ -v /dev/:/dev/ \
                -e OSD_DEVICE=/dev/xvdf \
                ceph/daemon zap_device

    - Prepare the volume using ceph-volume command

               docker run --rm --name cephvolprep --net=host --ipc=host --privileged=true \
               -v /var/lib/ceph:/var/lib/ceph/ -v /var/log/ceph:/var/log/ceph/ \
               -v /etc/ceph:/etc/ceph -v /dev/:/dev/ -v /run/lock/lvm:/run/lock/lvm:z \
               -v /run/lvm/:/run/lvm/ -v /var/run/udev/:/var/run/udev/:z \
               --entrypoint ceph-volume ceph/daemon lvm prepare --bluestore --data /dev/xvdf
 
    - Getting the OSD-ID

               docker run --rm --name cephvolprep --net=host --ipc=host --privileged=true \
               -v /var/lib/ceph:/var/lib/ceph/ -v /var/log/ceph:/var/log/ceph/ \
               -v /etc/ceph:/etc/ceph -v /dev/:/dev/ -v /run/lock/lvm:/run/lock/lvm:z \
               -v /run/lvm/:/run/lvm/ -v /var/run/udev/:/var/run/udev/:z \
               --entrypoint ceph-volume ceph/daemon lvm list --format json
        
    - From the output, get the OSD-ID so that we can activate the OSD by starting the ceph-osd node using osd_ceph_volume_activate command.

               docker run -d --name ceph-osd --net=host --restart always --pid=host --privileged=true \
               -v /var/lib/ceph:/var/lib/ceph/ -v /etc/ceph:/etc/ceph -v /dev/:/dev/ \
               -e OSD_ID=0 ceph/daemon osd_ceph_volume_activate

        - Please set the correct OSD-ID = {the OSD-ID from previous step}

5. Start the MDS

               docker run -d --net=host --name ceph-mds --restart always --pid=host  \
               -v /var/lib/ceph/:/var/lib/ceph/ -v /etc/ceph:/etc/ceph -e CEPHFS_CREATE=1 \
               -e CEPHFS_DATA_POOL_PG=100 -e CEPHFS_METADATA_POOL_PG=100 ceph/daemon mds

6. Other Setting (for server hosting OSD node)

    - Set number of copies for each data object

             docker exec -it ceph-osd ceph osd pool set cephfs_data size 2
             docker exec -it ceph-osd ceph osd pool set cephfs_metadata size 2

    - Disable disk scrubbing on VM Disks

             docker exec -it ceph-osd ceph osd set noscrub
             docker exec -it ceph-osd ceph osd set nodeep-scrub
