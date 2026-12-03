 [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# Lab 003: Create a Linux User with non-interactive shell 

## Requirements

To accommodate the backup agent tool's specifications, the system admin team at xFusionCorp Industries requires the creation of a user with a non-interactive shell. Here's your task:



Create a user named mariyam with a non-interactive shell on App Server 2 (hostname stapp02).


------------------------------

## Steps


Login to the app server and switch to root. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)


```bash
sshpass -p '******' ssh -o StrictHostKeyChecking=no steve@stapp02
sudo su -
******  
```

```bash
[root@stapp02 ~]# useradd -s /sbin/nologin mariyam

[root@stapp02 ~]# grep mariyam /etc/passwd
mariyam:x:1001:1001::/home/mariyam:/sbin/nologin

[root@stapp02 ~]# su - mariyam
This account is currently not available.
```



------------------------------

## Resources
