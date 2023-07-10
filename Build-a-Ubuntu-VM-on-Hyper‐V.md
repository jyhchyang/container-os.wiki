# Enable Hyper-V on Win 11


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

