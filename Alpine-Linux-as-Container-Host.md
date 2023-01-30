# Build a Alpine Linux VM

## Install Alpine Linux on Virtualbox

1. Download the Alpine Linux ISO from [here](https://www.alpinelinux.org/downloads/)

2. Create a VM on VirtualBox. Choose Linux as its type, Linux 64-2. bit as its version, 256M as its memory, 8G as its virtual disk drive.
> * Name: Alpine
> * ISO Image: select the ISO which you have downloaded in Step 1.
> * Type: Linux
> * Version: Other Linux (64-bit)
> * Memory: 2048 MB 
> * Virtual Disk: 20 GB
> * Network
> > Adapter 1 = Enable, NAT
> > Adapter 2 = Enable, Bridge

3. Start the VM

4. Login as `root` wihtout password.

5. Run `setup-alpine` to start the Installation Wizard. Enter the answers to the questions the Wizard asked. If any misoperations, press Ctrl + c to exit the Wizard. Then restart the Installation Wizard.

6. Wizard configuration:

> * Select keyboard layout [none]: 
> * Enter system hostname (short form, e.g. 'foo') [localhost] : alpine
> * Which one do you want to initialize? (or '?' or 'done') [eth0]
> * Ip address for eth0? (or 'dhcp', 'none', '?') [dhcp]
> * Do you want to do any manual network configuration? [no]
> * Which one do you want to initialize? (or '?' or 'done') [eth1]
> * Ip address for eth0? (or 'dhcp', 'none', '?') [dhcp]: 192.168.1.123/24
> * Gateway: 192.168.1.1
> * Do you want to do any manual network configuration? [no]
> * Changeing password for root
> * New password:
> * Retype Password:
> * Which timezone are you in? ('?' for list) [UTC]: Singapore
> * HTTP/FTP pxory URL?
> * Enter mirror number (1-21) or URL to add (or r/f/e/done) [f]
> * Which SSH server? ('openssh', 'dropbear' or 'none') [openssh]
> * Which NTP client to run? ('busybox', 'openntpd', 'chrony' or 'none') [chrony]
> * Available disks are:
> *   sda   (21.5 GB ATA    VBOX HARDDISK    )
> * Which disk(s) would you like to use? (or '?' for help or 'none') [none]
> * The following disk is selected:
> *   sda   (21.5 GB ATA      VBOX HARDDISK    )
* > WARNING: The following disk(s) will be erased:
* >   sda   (21.5 GB ATA      VBOX HARDDISK   )
* > WARNING: Erase the above disk(s) and continue? [y/N]: y
> * Instalation is complete. 

7. Shut down the virtual machine, remove the Alpine ISO from the virtual optical drive, then restart the virtual machine.

8. Login with the userid you have created and check the ip address:
```
alpine:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 08:00:27:3b:6d:56 brd ff:ff:ff:ff:ff:ff
    inet 10.0.2.15/24 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe3b:6d56/64 scope link 
       valid_lft forever preferred_lft forever
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 08:00:27:72:e6:4a brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.123/24 scope global eth1
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe72:e64a/64 scope link 
       valid_lft forever preferred_lft forever
```

9. Open the APK repository configuration file:
```
$ su
# vi /etc/apk/repositories
```

10. Add the following line:
```
http://dl-cdn.alpinelinux.org/alpine/latest-stable/community
```

11. To install Docker on Alpine Linux, run `apk add --update docker openrc`.

12. To start the Docker daemon at boot, run `rc-update add docker boot`.

13. To start the Docker daemon manually, run `service docker start`.

14. Execute `service docker status` to ensure the status is running.

15. Add 'docker-compose' in the 'Community' repository:
```
apk add docker-compose
```

16. Check cocker-compose version:
```
# docker-compose version
docker-compose version 1.29.2, build unknown
docker-py version: 5.0.3
CPython version: 3.10.9
OpenSSL version: OpenSSL 3.0.7 1 Nov 2022
```

17. 










