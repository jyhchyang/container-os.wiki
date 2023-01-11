# Objectives:

* To experiment using [RancherOS](https://www.rancher.com/) as the host OS for docker container
* To deploy a VPN container using [Gluetun VPN client](https://github.com/qdm12/gluetun)
* To build a bittorrent docker container

# Build a RancherOS VM

## Install RancherOS on Virtualbox

1. Download the RacherOS ISO from [here](https://rancher.com/docs/os/v1.x/en/installation/workstation//docker-machine/)

2. The Default switch in Hyper-V is an internal switch and automatically uses NAT. Since we need the downloader to access internet, we need to create an External virtual switch, and connect the Hyper-V virtual machines to this External virtual switch. The official documentation can be found [here](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/connect-to-network).
3. Create a VM on Hyper-V using ISO image:
> * Name: RancherOS
> * Use Generation 1
> * Startup memory: 2048 MB (Memory requirement for RancherOS is 1 GB)
> * Connection: Choose the external virtual switch you have created above
> * Connect virtual harddisk, choose Install an operationg system from ISO image
4. Boot the system with the ISO
5. RancherOS is auto-login. I prefer to use ssh, so I have to change the password of the default account. Connect to the VM from Hyper-V:
```
[rancher@rancher ~]$ sudo passwd rancher
```
6. Check the IP of your RancherOS VM
```
[rancher@rancher ~]$ ip a
```
7. Login to your VM via ssh to its IP address


## Test the RancherOS VM by installing [Linux-Dash](https://afaqurk.github.io/linux-dash/#/system-status)
1. Run the Linux Dash container in System Docker
```
$ sudo system-docker run -d --net=host --name busydash husseingalal/busydash
```
2. After running the container, you can see the monitoring server by accessing `http://<IP_OF_MACHINE>`.

## Make permanent

By default, Rancher OS won’t let you login using password. When using the native Busybox console, any changes to the console will be lost after reboots, only changes to `/home` or `/opt` will be persistent. Hence, we need to ssh via key. You have to generate SSH public and private key pairs on your computer from where you are planning to access Rancher OS. 

1. Generate SSH key pair on mac
> a. Open a new Terminal window <br>
> b. Type `ssh-keygen -b 4096 -t rsa` <br> 
> c. You will be prompted to enter a filename. By default, your keys will be saved as id_rsa and id_rsa.pub. Simply press Enter to confirm the default. <br>
> d. When prompted, enter a passphrase. <br>
> e. This will created a hidden directory called .ssh that contains both your public (id_rsa.pub) and private (id_rsa.) key files. <br>

2. Create `cloud-config.yml`
```
#cloud-config
 
rancher:
network:
interfaces:
eth0:
dhcp: yes
dns:
nameservers:
- 1.1.1.1
- 8.8.8.8
```
 
ssh_authorized_keys:
- <Replace this with the contents of the `cat ~/.ssh/id_rsa.pub` command>


1. Create the `/opt/rancher/bin/start.sh` script, and add the Docker start line to launch the Docker at each startup.
```
$ sudo mkdir -p /opt/rancher/bin
$ echo "sudo system-docker start busydash" | sudo tee -a /opt/rancher/bin/start.sh
$ sudo chmod 755 /opt/rancher/bin/start.sh
```

# Deploy a VPN container

[Gluetun VPN client](https://github.com/qdm12/gluetun) is a lightweight swiss-knife-like VPN client to multiple VPN service providers. It is based on Apline and supports both OpenVPN and Wireguard. 
I use this VPN client to connect to my [Surfshark](https://surfshark.com/) VPN for any download.





# Build the utorrent container


