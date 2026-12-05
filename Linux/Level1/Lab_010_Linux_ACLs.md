------------------------------

- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# Lab 010: Linux Access Control List

## Requirements

After conducting a security audit within the Stratos DC, the Nautilus security team discovered misconfigured permissions on critical files. To address this, corrective actions are being taken by the production support team. Specifically, the file named /etc/hostname on Nautilus App 3 server requires adjustments to its Access Control Lists (ACLs) as follows:



1. The file's user owner and group owner should be set to root.

2. Others should possess read only permissions on the file.

3. User siva must not have any permissions on the file.

4. User garrett should be granted read only permission on the file.
------------------------------

## Steps


Login to the app server and switch to root. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)


```bash
sshpass -p  '********' ssh -o StrictHostKeyChecking=no tony@172.16.238.10
sudo su -
********  
```
```bash
[root@stapp03 ~]# ls -ltr /etc/hostname 
-rw-r--r-- 1 root root 8 Dec  5 13:15 /etc/hostname
[root@stapp03 ~]# getfacl /etc/hostname 
getfacl: Removing leading '/' from absolute path names
# file: etc/hostname
# owner: root
# group: root
user::rw-
group::r--
other::r--

```
```bash 
[root@stapp03 ~]# setfacl -m u:siva:-,garrett:r /etc/hostname 
[root@stapp03 ~]# getfacl /etc/hostname 
getfacl: Removing leading '/' from absolute path names
# file: etc/hostname
# owner: root
# group: root
user::rw-
user:siva:---
user:garrett:r--
group::r--
mask::r--
other::r--

```

------------------------------

## Resources
