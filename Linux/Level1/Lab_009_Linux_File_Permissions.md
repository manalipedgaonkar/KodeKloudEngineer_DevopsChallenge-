
- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# Lab 009: Linux File Permissions

## Requirements
In a bid to automate backup processes, the xFusionCorp Industries sysadmin team has developed a new bash script named xfusioncorp.sh. While the script has been distributed to all necessary servers, it lacks executable permissions on App Server 1 within the Stratos Datacenter.



Your task is to grant executable permissions to the /tmp/xfusioncorp.sh script on App Server 1. Additionally, ensure that all users have the capability to execute it (any user must be able to run it directly, for example /tmp/xfusioncorp.sh).
------------------------------

## Steps


Login to the app server and switch to root. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)


```bash
ssh tony@stapp01
sudo su -
*****  
```
```bash
[root@stapp01 ~]# ls -ltr /tmp/xfusioncorp.sh
---------- 1 root root 40 Jul 26 17:04 /tmp/xfusioncorp.sh
[root@stapp01 ~]# 
[root@stapp01 ~]# chmod o+rx /tmp/xfusioncorp.sh
[root@stapp01 ~]# 
[root@stapp01 ~]# ls -ltr /tmp/xfusioncorp.sh
-------r-x 1 root root 40 Jul 26 17:04 /tmp/xfusioncorp.sh
[root@stapp01 ~]# 
[root@stapp01 ~]# exit
logout
[tony@stapp01 ~]$ 
[tony@stapp01 ~]$ /tmp/xfusioncorp.sh 
Welcome To KodeKloud 
```


------------------------------

## Resources
