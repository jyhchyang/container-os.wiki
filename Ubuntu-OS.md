# Build a Ubuntu VM on Virtualbox

## Install Ubuntu on Virtualbox

1. Download the Ubuntu Server 22.04 LTS ISO from [here](https://ubuntu.com/#download)

2. Create a VM on VirtualBox. Choose Linux as its type, Linux 64-bit as its version.
> * Name: ubuntu
> * ISO Image: select the ISO which you have downloaded in Step 1.
> * Type: Linux
> * Version: Ubuntu Linux (64-bit)
> * Memory: 4096 MB 
> * Virtual Disk: 50 GB
> * Network
> > Adapter 1 = Enable, Bridge

3. Start the VM


## Installing Virtualbox guest additions on Ubuntu 22.04 LTS
1. Temporary resolve

```
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf > /dev/null
```

2. Install the following packages from the standard Ubuntu repository:
```
$ sudo add-apt-repository multiverse
$ sudo apt update
$ sudo apt install virtualbox-guest-utils virtualbox-guest-x11
```

3. Reboot the VM to take effect
```
$ sudo reboot
```

4. Confirm that Virtualbox guest additions is running on your system
```
$ lsmod  | grep vbox
vboxsf                 36864  1
vboxguest              45056  2 vboxsf
