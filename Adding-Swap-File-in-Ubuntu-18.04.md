Checking and verifying
```
swapon --show
free -h
cat /proc/sys/vm/swappiness
cat /proc/sys/vm/vfs_cache_pressure
```

Create Swap file
```
fallocate -l 8G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
```

Make Swap File Permanent
```
echo '/swapfile none swap sw 0 0' | tee -a /etc/fstab
```

Tweak Swap File setting
```
sysctl vm.swappiness=10
sysctl vm.vfs_cache_pressure=50
```

Make the tweak permanent
```
echo 'vm.swappiness=10' | tee -a /etc/sysctl.conf
echo 'vm.vfs_cache_pressure=50' | tee -a /etc/sysctl.conf
```
