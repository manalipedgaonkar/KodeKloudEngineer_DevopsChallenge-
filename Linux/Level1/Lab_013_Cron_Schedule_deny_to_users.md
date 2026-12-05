------------------------------

- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# Lab 013: Cron schedule deny to users

## Requirements
In alignment with security compliance standards, the Nautilus project team has opted to impose restrictions on crontab access. Specifically, only designated users will be permitted to create or update cron jobs.



Configure crontab access on App Server 2 as follows: Allow crontab access to siva user while denying access to the ryan user.

------------------------------

## Steps

Login to the app server and switch to root. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)


```bash
ssh steve@stapp02
The authenticity of host 'stapp02 (10.244.195.222)' can't be established.
ED25519 key fingerprint is SHA256:P/979EPOi/WLmI4zG5zhp/rajA2QGqTAR00QMP6aL+U.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'stapp02' (ED25519) to the list of known hosts.
steve@stapp02's password: 
[steve@stapp02 ~]$ sudo su -
********  
```

Create the **cron.allow** file and add rose's name. Add  **ben**'s name to the **cron.deny** file.

```bash
[root@stapp02 ~]# echo "siva" >> /etc/corn.allow
[root@stapp02 ~]# echo "ryan">> /etc/corn.deny
```

To test, switch to user **rose** and test cron. Do the same for user **ben.**

[root@stapp02 ~]# sudo -u siva crontab -l
no crontab for siva
[root@stapp02 ~]# sudo -u rod crontab -l
You (rod) are not allowed to use this program (crontab)
See crontab(1) for more information
[root@stapp02 ~]# 
```

------------------------------

## Resources
