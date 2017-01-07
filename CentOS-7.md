# CentOS 7 1611 

## Initial diskspace footprint

````
[root@localhost ~]# uname -sr
Linux 3.10.0-514.el7.x86_64
[root@localhost ~]# cat /etc/centos-release
CentOS Linux release 7.3.1611 (Core)
[root@localhost ~]# df -h
Filesystem           Size  Used Avail Use% Mounted on
/dev/mapper/cl-root  8.0G 1019M  7.0G  13% /
devtmpfs             478M     0  478M   0% /dev
tmpfs                489M     0  489M   0% /dev/shm
tmpfs                489M  6.7M  482M   2% /run
tmpfs                489M     0  489M   0% /sys/fs/cgroup
/dev/sda1           1014M  139M  876M  14% /boot
tmpfs                 98M     0   98M   0% /run/user/0
[root@localhost ~]#
````

## Networking

No network at first boot (VMware Player, NAT), have to run `dhclient`.