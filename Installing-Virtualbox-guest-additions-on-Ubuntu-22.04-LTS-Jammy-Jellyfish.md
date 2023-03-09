The easiest way to install Virtualbox guest additions on Ubuntu 22.04 LTS Jammy Jellyfish is to install from the standard Ubuntu repository:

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
```

