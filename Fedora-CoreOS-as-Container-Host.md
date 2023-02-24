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
storage:
  files:
    - path: /etc/NetworkManager/system-connections/enp0s8.nmconnection
      mode: 0600
      contents:
        inline: |
          [connection]
          id=enp0s8
          type=ethernet
          interface-name=enp0s8
          [ipv4]
          address1=192.168.1.123/24,192.168.1.1
          dns=8.8.8.8;
          dns-search=
          may-fail=false
          method=manual
```

2. Use Butane to convert the Butane config into an Ignition (JSON) config.

Read [here](https://coreos.github.io/butane/getting-started/) to install butane

```
butane --pretty --strict config.bu > config.ign
```
or
```
docker run -i --rm quay.io/coreos/fcct:release --pretty --strict < config.bu > config.ign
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


1. Login with the userid `core` you have created and check the ip address:
```
[core@localhost ~]$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:3f:b8:a9 brd ff:ff:ff:ff:ff:ff
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic noprefixroute enp0s3
       valid_lft 86356sec preferred_lft 86356sec
    inet6 fe80::a7e5:8d2d:9885:3cb9/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
3: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:47:76:34 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.123/24 brd 192.168.1.255 scope global noprefixroute enp0s8
       valid_lft forever preferred_lft forever
    inet6 fe80::c151:35d0:6264:7e44/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

2. Check docker version:

```
[core@localhost ~]$ docker -v
Docker version 20.10.21, build baeda1f
```
3. Run linux-dash docker container to verify

```
[core@localhost ~]$ sudo docker run -d --net=host --name busydash husseingalal/busydash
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
4. Verify linux-dash by: `http://192.168.1.123`

