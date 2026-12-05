------------------------------

- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# Lab 007: Disable Root Login

## Requirements

Following security audits, the xFusionCorp Industries security team has rolled out new protocols, including the restriction of direct root SSH login.



Your task is to disable direct SSH root login on all app servers (stapp01, stapp02 and stapp03) within the Stratos Datacenter. Make sure the change is applied to the running SSH service on each server.

------------------------------

## Steps


Login to the app server 1 and switch to root. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)


```bash
sshpass -p  '********' ssh -o StrictHostKeyChecking=no tony@172.16.238.10
sudo su -
******** 
```
```bash
[root@stapp01 ~]#  sudo vi /etc/ssh/sshd_config

......................
#	change yes to no
PermitRootLogin no
......................
```
```bash
[root@stapp01 ~]# grep PermitRootLogin /etc/ssh/sshd_config
PermitRootLogin no
# the setting of "PermitRootLogin without-password". 
```
```bash
sudo systemctl enable sshd
sudo systemctl restart sshd
sudo systemctl status sshd
```

Repeat the same steps on App server 2 and 3. 

------------------------------

## Resources
