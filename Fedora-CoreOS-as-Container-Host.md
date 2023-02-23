# Build a CoreOS VM

## Install CoreOS on Virtualbox

1. Download the Fedora CoreOS ISO from [here](https://getfedora.org/de/coreos/download)

2. Create a VM on VirtualBox. Choose Linux as its type, Linux 64-bit as its version.
> * Name: CoreOS
> * ISO Image: select the ISO which you have downloaded in Step 1.
> * Type: Linux
> * Version: Other Linux (64-bit)
> * Memory: 2048 MB 
> * Processor: 2 CPU
> * Virtual Disk: 20 GB
> * Network
> > Adapter 1 = Enable, NAT
> > Adapter 2 = Enable, Bridge

3. Start the VM, you will get the core@localhost prompt. 

## Create an Ignition file

Ignition is a low-level system configuration utility. The Ignition executable is part of the temporary initial root filesystem, the initramfs. When Ignition runs [on the first boot](https://coreos.github.io/ignition/rationale/#ignition-runs-only-on-the-first-boot), it finds configuration data in a named location for a given environment, such as a file or URL, and applies it to the machine before switch_root is called to pivot to the machine’s root filesystem.

Read more about [Ignition](https://coreos.github.io/ignition/examples/).

1. Create a sample Ignition file `example.bu`
that modifies the default Fedora CoreOS user core to allow this user to log in with an SSH key.

```
variant: fcos
version: 1.4.0
passwd:
  users:
    - name: core
      ssh_authorized_keys:
        - ssh-rsa AAAA...
```

2. Use Butane to convert the Butane config into an Ignition (JSON) config.

Read [here](https://coreos.github.io/butane/getting-started/) to install butane

```
butane --pretty --strict config.bu > config.ign
```

## Getting the config file into VM

1. The easiest way to do this is in your directory with the `example.ign` run the following to start a simple python3 webserver.:

```
python3 -m http.server
```

2. On the CoreOS VM, run a curl to bring it to the box: 
```
curl -LO <Host IP address>:8000/config.ign
```

Note: by default the python server runs on port 8000. You should now have your config.ign on your Fedora CoreOS machine.

## Install the base image

1. Run the coreos install using the followig basic command:
```
sudo coreos-installer install /dev/sda --ignition-file config.ign
```
You should see a default image being pulled down, and it should inject your config.ign file. It will be done when you see:
```
Install complete.
```

2. Shutdown the VM to remove the ISO image from the Virtual Drive using:
```
sudo shutdown -h now 
```

3. Power up the machine again.

This will start going through the first boot, and then you should see:

```
localhost
```

### Verify your installation


3. Boot a fresh Fedora CoreOS image with the resulting Ignition configuration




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

17. Run linux-dash docker container to verify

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
18. Verify linux-dash by: `http://<IP_of_machine>`

