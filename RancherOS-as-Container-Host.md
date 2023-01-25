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
```
 
ssh_authorized_keys:
- <Replace this with the contents of the `cat ~/.ssh/id_rsa.pub` command>


1. Create the `/opt/rancher/bin/start.sh` script, and add the Docker start line to launch the Docker at each startup.
```
$ sudo mkdir -p /opt/rancher/bin
$ echo "sudo system-docker start busydash" | sudo tee -a /opt/rancher/bin/start.sh
$ sudo chmod 755 /opt/rancher/bin/start.sh
```

## Making Changes after Setup

To update RancherOS configuration after booting, the `ros config set <key> <value>` command can be used.
For more complicated settings, like the [sysctl settings](https://rancher.com/docs/os/v1.2/en/configuration/sysctl/), you can also create a small YAML file and then run `sudo ros config merge -i <your yaml file>`. Any changes will be saved on disk and a reboot will be required for changes to be applied.

1. Check current configuration
```
[rancher@downloader ~]$ sudo ros config export
hostname: downloader
rancher:
  environment:
    EXTRA_CMDLINE: /init
  state:
    dev: LABEL=RANCHER_STATE
    wait: true
ssh_authorized_keys:
- ssh-rsa <Your public key>
```
2. Set DNS servers
`$ sudo ros config set rancher.network.dns.nameservers "['8.8.8.8','8.8.4.4']"`

3. Check the DNS servers by using `get` command
```
$ sudo ros config get rancher.network.dns.nameservers                        
- 8.8.8.8
- 8.8.4.4
```

4. Change `eth1` to static ip
Check the current ip using `ifconfig`
```
eth1      Link encap:Ethernet  HWaddr 08:00:27:CE:10:E4  
          inet addr:192.168.1.122  Bcast:192.168.1.255  Mask:255.255.255.0
          inet6 addr: fe80::a00:27ff:fece:10e4/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:3043407 errors:0 dropped:8 overruns:0 frame:0
          TX packets:116069 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:1198550217 (1.1 GiB)  TX bytes:16418849 (15.6 MiB)
```
Change the eth1 to static IP 192.168.1.123

```
$ sudo ros config set rancher.network.interfaces.eth1.address 192.168.1.123/24
$ sudo ros config set rancher.network.interfaces.eth1.gateway 192.168.1.1
$ sudo ros config set rancher.network.interfaces.eth1.mtu 1500
$ sudo ros config set rancher.network.interfaces.eth1.dhcp false
```

5. Verify the configuration
```
$ sudo ros config export
hostname: downloader
rancher:
  environment:
    EXTRA_CMDLINE: /init
  network:
    dns:
      nameservers:
      - 8.8.8.8
      - 8.8.4.4
    interfaces:
      eth1:
        address: 192.168.1.123/24
        dhcp: false
        gateway: 192.168.1.1
        mtu: 1500
  state:
    dev: LABEL=RANCHER_STATE
    wait: true
ssh_authorized_keys:
- ssh-rsa <public key>
```

6. Restart the VM 
`sudo shutdown -r now`

7. Check the IP address by ssh into `192.168.1.123`
```
$ ifconfig
eth1      Link encap:Ethernet  HWaddr 08:00:27:CE:10:E4  
          inet addr:192.168.1.123  Bcast:192.168.1.255  Mask:255.255.255.0
          inet6 addr: fe80::a00:27ff:fece:10e4/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:570 errors:0 dropped:0 overruns:0 frame:0
          TX packets:289 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:125125 (122.1 KiB)  TX bytes:35958 (35.1 KiB)
```
