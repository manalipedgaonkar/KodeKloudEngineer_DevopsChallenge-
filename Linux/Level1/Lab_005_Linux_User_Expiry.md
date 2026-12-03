------------------------------

- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# Lab 005: Linux User Expiry

## Requirements

A developer named rose has been assigned Nautilus project temporarily as a backup resource. As a temporary resource for this project, we need a temporary user for rose. It’s a good idea to create a user with an expiration date so that the user won't be able to access servers beyond that point.

Create a user named mariyam on App Server 3 in Stratos Datacenter. Set the expiry date to 2027-03-28, ensuring the user is created in lowercase as per standard protocol.

------------------------------

## Steps


Login to the app server and switch to root. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)


```bash
sshpass -p  '*******' ssh -o StrictHostKeyChecking=no banner@172.16.238.10 or
shh banner@stapp03
sudo su -
*******  
```
```bash
[root@stapp03 ~]# useradd -e 2027-03-28 mariyam
[root@stapp03 ~]# grep mariyam /etc/passwd
mariyam:x:1001:1001::/home/mariyam:/bin/bash

[root@stapp01 ~]# chage -l mariyam  
Last password change                                    : Dec 03, 2026
Password expires                                        : never
Password inactive                                       : never
Account expires                                         : Mar 28, 2027
Minimum number of days between password change          : 0
Maximum number of days between password change          : 99999
Number of days of warning before password expires       : 7
```


------------------------------

## Resources
