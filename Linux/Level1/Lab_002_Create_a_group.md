
------------------------------

- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# Lab 002: Create a Group

## Requirements

There are specific access levels for users defined by the xFusionCorp Industries system admin team. Rather than providing access levels to every individual user, the team has decided to create groups with required access levels and add users to that groups as needed. See the following requirements:

a. Create a group named nautilus_noc across all App servers within the Stratos Datacenter.


b. Add the user sonya into the nautilus_noc group on all App servers. If the user doesn't exist, create it as well.

------------------------------

## Steps


Login to the app server and switch to root. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)


```bash
ssh tony@172.16.238.10
sudo su -
*********  
```

```bash
[root@stapp01 ~]# id sonya
id: ‘sonya’: no such user  
```

```bash
[root@stapp01 ~]# groupadd nautilus_noc
[root@stapp01 ~]# grep nautilus /etc/group
nautilus_admin_users:x:1002: 
```

```bash
[root@stapp01 ~]# useradd -G nautilus_noc sonya

[root@stapp01 ~]# id sonya
uid=1002(sonya) gid=1003(sonya) groups=1003(sonya),1002(nautilus_noc)

[root@stapp01 ~]# grep nautilus /etc/group
nautilus_noc:x:1002:sonya
```

Repeat the same steps on App server 2 and 3.


------------------------------

## Resources
