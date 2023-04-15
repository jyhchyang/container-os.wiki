# Build a Alpine Linux VM

## Install Alpine Linux on Virtualbox

1. Download the Alpine Linux ISO from [here](https://www.alpinelinux.org/downloads/)

2. Create a VM on VirtualBox. Choose Linux as its type, Linux 64-bit as its version.
> * Name: Alpine
> * ISO Image: select the ISO which you have downloaded in Step 1.
> * Type: Linux
> * Version: Other Linux (64-bit)
> * Memory: 2048 MB 
> * Virtual Disk: 20 GB
> * Network
> > Adapter 1 = Enable, Bridge

3. Start the VM

4. Login as `root` without password.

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
> * DNS domain name? (e.g 'bar.com')
> * DNS nameserver(s): `192.168.1.1`
> * Do you want to do any manual network configuration? [no]
> * Changeing password for root
> * New password:
> * Retype Password:
> * Which timezone are you in? ('?' for list) [UTC]: Singapore
> * HTTP/FTP pxory URL? none
> * Which NTP client to run? ('busybox', 'openntpd', 'chrony' or 'none') [chrony]
> * Enter mirror number (1-21) or URL to add (or r/f/e/done) [f]
> * Which SSH server? ('openssh', 'dropbear' or 'none') [openssh]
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
    link/ether 08:00:27:72:e6:4a brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.123/24 scope global eth1
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe72:e64a/64 scope link 
       valid_lft forever preferred_lft forever
```

## Install Python on Alpine

We will need python to support Ansible 

1. Run a system update and upgrade
```
# apk update && apk upgrade --available 
fetch http://download.nus.edu.sg/mirror/alpine/v3.17/main/x86_64/APKINDEX.tar.gz
v3.17.2-300-g742ab8b6a3a [http://download.nus.edu.sg/mirror/alpine/v3.17/main]
OK: 4999 distinct packages available
(1/5) Upgrading alpine-conf (3.15.1-r0 -> 3.15.1-r1)
(2/5) Upgrading libcrypto3 (3.0.8-r0 -> 3.0.8-r2)
(3/5) Upgrading libssl3 (3.0.8-r0 -> 3.0.8-r2)
(4/5) Upgrading linux-virt (5.15.103-r0 -> 5.15.104-r0)
(5/5) Upgrading openssl (3.0.8-r0 -> 3.0.8-r2)
Executing busybox-1.35.0-r29.trigger
Executing kmod-30-r1.trigger
Executing mkinitfs-3.7.0-r0.trigger
==> initramfs: creating /boot/initramfs-virt
Executing syslinux-6.04_pre1-r11.trigger
/boot is device /dev/sda1
OK: 64 MiB in 69 packages
```

2. Install the latest version of Python i.e 3.x from the following command:
```
# apk add --update python3
(1/9) Installing libbz2 (1.0.8-r4)
(2/9) Installing libexpat (2.5.0-r0)
(3/9) Installing gdbm (1.23-r0)
(4/9) Installing libgcc (12.2.1_git20220924-r4)
(5/9) Installing libstdc++ (12.2.1_git20220924-r4)
(6/9) Installing mpdecimal (2.5.1-r1)
(7/9) Installing readline (8.2.0-r0)
(8/9) Installing sqlite-libs (3.40.1-r0)
(9/9) Installing python3 (3.10.10-r0)
Executing busybox-1.35.0-r29.trigger
OK: 117 MiB in 78 packages
```

3. Verify the installed Python version
```
server1:~$ python3 -V
Python 3.10.10
```


## Install Docker on Alpine

1. Open the APK repository configuration file:
```
$ su
# vi /etc/apk/repositories
```

2. Add the following line:
```
http://dl-cdn.alpinelinux.org/alpine/latest-stable/community
```

3. To install Docker on Alpine Linux, run `apk add --update docker openrc`.

4. To start the Docker daemon at boot, run `rc-update add docker boot`.

5. To start the Docker daemon manually, run `service docker start`.

6. Execute `service docker status` to ensure the status is running.

7. Add 'docker-compose' in the 'Community' repository:
```
apk add docker-compose
```

8. Check docker-compose version:
```
# docker-compose version
docker-compose version 1.29.2, build unknown
docker-py version: 5.0.3
CPython version: 3.10.9
OpenSSL version: OpenSSL 3.0.7 1 Nov 2022
```
## Verify your installation

1. Run linux-dash docker container to verify

```
# docker run -d --net=host --name busydash husseingalal/busydash
Unable to find image 'husseingalal/busydash:latest' locally
latest: Pulling from husseingalal/busydash
Image docker.io/husseingalal/busydash:latest uses outdated schema1 manifest format. Please upgrade to a schema2 image for better future compatibility. More information at https://docs.docker.com/registry/spec/deprecated-schema-v1/
a3ed95caeb02: Pull complete 
77c6c00e8b61: Pull complete 
61b90c8094ba: Pull complete 
96b542aa9fae: Pull complete 
91e17655d143: Pull complete 
bdd6cb71a978: Pull complete 
03f992b49be8: Pull complete 
64e8468540cc: Pull complete 
14be491579b8: Pull complete 
30f74aaace40: Pull complete 
540b8cc897d9: Pull complete 
9f8716834f9f: Pull complete 
Digest: sha256:84aa3d2cd142e9954abe3a76af1c552d32c7c68ca415a5aa4ea522af3a38118c
Status: Downloaded newer image for husseingalal/busydash:latest
70a785e250ad80563ecc652e94090758d0f008aa6a65f7f7cbf5ebf74ebe7d50
```
2. Verify linux-dash by: `http://<IP_of_machine>`

## Install Virtualbox Guest Addition for shared folder

1. Create a mount point
```
# mkdir -p /mnt/outside
```
2. Install the linux-virt package
```
# apk add linux-virt
```

3. Reboot the VM
```
# reboot
```
4. Add vboxsf module to the kernel
```
# modprobe -a vboxsf 
```

5. Mount the `vbox_shared` folder created from Virtualbox GUI
```
# mount -t vboxsf vbox_shared /mnt/outside
```

6. To set up a permanent share, enable vboxsf module and mount at startup. 
```
echo vboxsf > /etc/modules-load.d/vboxsf.conf
rc-update add local default
mkdir /mnt/outside
echo mount -t vboxsf vbox_shared /mnt/outside > /etc/local.d/outside.start
chmod +x /etc/local.d/outside.start
```

## Install rsyslog to forward log to remote host

1. Run the following commands
```
cd /etc/apk/keys
wget http://alpine.adiscon.com/rsyslog@lists.adiscon.com-5a55e598.rsa.pub
echo 'http://alpine.adiscon.com/3.7/stable' >> /etc/apk/repositories
apk update
apk add rsyslog
```

2. Edit `/etc/rsyslog.conf` to uncomment the remote syslog forwarding

3. Restart the rsyslog service by run the command `# service rsyslog restart`



