------------------------------

- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# Lab 012: Linux Remote Copy

## Requirements

A Nautilus developer has stored confidential data on the jump host within Stratos DC. To ensure security and compliance, this data must be transferred to one of the app servers. Given developers lack direct access to these servers, the system admin team has been enlisted for assistance.



Copy /tmp/nautilus.txt.gpg file from jump server to App Server 3 placing it in the directory /home/nfsshare.

------------------------------

## Steps


On the jumphost, switch to root and check the file first. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)


```bash
thor@jump_host ~$ sudo su -
[root@jump_host ~]# 
[root@jump_host ~]# 
[root@jump_host ~]# ls -la /tmp | grep nautilus
-rw-r--r-- 1 root root  105 Jul 26 17:34 nautilus.txt.gpg
[root@jump_host ~]# 
[root@jump_host ~]# cat /tmp/nautilus.txt.gpg;echo
T7/Xk8Rd=;l8
            Jl36{@32wGN$[h,b
                            P!j֔C+JMdO
```

Copy the file to App server 3 in the /tmp directory. 

```bash 
thor@jump-host ~$ scp -r /tmp/nautilus.txt.gpg banner@stapp03:/tmp
The authenticity of host 'stapp03 (10.244.244.176)' can't be established.
ED25519 key fingerprint is SHA256:gj6GvyvB42b/VZH2dbJYBc++vNagsnpCiXRcGmwOUwQ.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'stapp03' (ED25519) to the list of known hosts.
banner@stapp03's password: 
nautilus.txt.gpg           
```

Now login to the app server and switch to root. Move the file from /tmp to the specified directory.

```bash
ssh banner@stapp03
banner@stapp03's password: 
[banner@stapp03 ~]$ mv /tmp/nautilus.txt.gpg /home/nfsshare
[banner@stapp03 ~]$
[banner@stapp03 ~]$ ls -ltr /home/nfsshare/
total 4
-rw-r--r-- 1 banner banner 105 Dec  5 14:01 nautilus.txt.gpg
[banner@stapp03 ~]$ 
```


------------------------------

## Resources
