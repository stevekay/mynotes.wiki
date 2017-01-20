# LG OLED55B6V

## nmap probing

````
[root@localhost ~]# nmap 192.168.0.9

Starting Nmap 6.40 ( http://nmap.org ) at 2017-01-07 17:40 GMT
Nmap scan report for 192.168.0.9
Host is up (1.4s latency).
Not shown: 996 closed ports
PORT     STATE    SERVICE
514/tcp  filtered shell
3000/tcp open     ppp
3001/tcp open     nessus
9998/tcp open     distinct32

Nmap done: 1 IP address (1 host up) scanned in 15.09 seconds
[root@localhost ~]#
````

# Port 514


# Port 3000

````
[root@localhost ~]# wget -qO - http://192.168.0.9:3000
Hello world
[root@localhost ~]#
````

# Port 3001

No response via wget.

# Controlling TV from web page
## Install Apache

````
[steve@localhost ~]$ cat /etc/centos-release
CentOS Linux release 7.3.1611 (Core)
[steve@localhost ~]$ uname -sr
Linux 3.10.0-514.6.1.el7.x86_64
[steve@localhost ~]$ sudo yum install httpd
[steve@localhost ~]$ sudo systemctl enable httpd.service
[steve@localhost ~]$ sudo systemctl start httpd.service
[steve@localhost ~]$ sudo firewall-cmd --zone=public --add-port=80/tcp --permanent
[steve@localhost ~]$ sudo firewall-cmd --reload
[steve@localhost ~]$ 
````

https://github.com/msloth/lgtv.js