This setup does not provide encryption and security. only suitable to internal lan NFS sharing

# Create docker-compose.yml file

```
# docker-compose.yml
version: '2.4'


# NFS service require privileged mode,
# Swarm does not support privileged mode and
# only can run this script using docker-compose
# To run this in backgroud
#   docker-compose up -d
#
services:
  nfs-server:
    image: erichough/nfs-server
    volumes:
      # The root share will be location at /storage on the host
      - /storage:/export
      # The exports will be kept in /storage/setupnfs directory.
      - /storage/setupnfs/exports:/etc/exports:ro
    ports:
# NFS4 only need port 2049
      - "2049:2049"
# for NFS3 require to open port below,
#      - 2049:2049/udp
#      - 111:111
#      - 111:111/udp
#      - 32765:32765
#      - 32765:32765/udp
#      - 32767:32767
#      - 32767:32767/udp
    restart: always
    privileged: true

```

# Create exports file in /storage/setupnfs directory
```
# Example for NFSv4:
# /export/root        network/maskbit(rw,sync,fsid=0,crossmnt,no_subtree_check)
# /export/root/homes  network/maskbit(rw,sync,no_subtree_check)

/export/root         10.5.1.0/24(rw,fsid=0,crossmnt,sync,no_subtree_check,no_root_squash)
/export/root/data    10.5.1.0/24(rw,sync,no_subtree_check)
/export/root/data3   10.5.1.0/24(rw,sync,no_subtree_check)
```
# Create a startup file, start.sh
```
modprobe nfs
modprobe nfsd
docker-compose up -d
```

# Other info

* NFS client only installation
```
apt install -y nfs-common

```
* mounting NFS4 share
```
mount.nfs4 nfs_server:/data /mnt
```
* Making the mount permanent
```
echo 'server:/data  /mnt  nfs4  auto,nofail,noatime,nolock,intr,tcp,actimeo=1800 0 0' | tee -a /etc/fstab
```

# Further info
* [How To Set Up an NFS Mount on Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nfs-mount-on-ubuntu-18-04)

* [NFS4 Howto](https://help.ubuntu.com/community/NFSv4Howto)