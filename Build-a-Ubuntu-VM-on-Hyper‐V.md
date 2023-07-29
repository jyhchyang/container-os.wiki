# Enable Hyper-V on Win 11

# Insall Openssh 

1. System Update
```
$ sudo apt update && sudo apt upgrade
```

2. Install Openssh
```
$ sudo apt install openssh-server
```

3. Enable Openssh
```
sudo systemctl enable --now ssh
```

4. Check Openssh status
```
$ sudo systemctl status ssh
```

# Install Docker from the Official Repository
1. Update the Repository 
```
sudo apt update
```

2. Install Prerequisite Packages
```
sudo apt install apt-transport-https ca-certificates curl software-properties-common -y
```

3. Add GPG Key
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

4. Add Docker Repository
```
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

5. Specify Installation Source
```
apt-cache policy docker-ce
```

6. Install Docker
```
sudo apt install docker-ce -y
```

7. Check Docker Status
```
sudo systemctl status docker
```

# Increase the disk space in Ubuntu VM on Hyper-V

## In the Hyper-V Manager
1. Stop the Ubuntu virtual machine.
2. Delete any save points you might have created for the VM.
3. Select the virtual machine and go to “Settings”.
4. Select the hard disk under the “Hardware” section.
5. Under the path of the “Virtual hard disk”, click “edit”
6. Follow the wizard, and choose to expand the hard disk. Choose your new disk size.

## In the Ubuntu VM
```
sudo apt install cloud-guest-utils
sudo parted /dev/sda
(parted) > resizepart 1

When prompted for the disk end, type:
-0

When parted is done, type "quit" to exit
```



