# setup

### Create another user to run the dnseed service.(if you want the dnseed service to co-exist with regular nodes on the same device,Otherwise, ignore it)
```
sudo su
useradd dnseed     || useradd -g sudo -d /home/dnseed -s /bin/bash -m dnseed
passwd dnseed
```
### run
```
./multiverse dnseed
```