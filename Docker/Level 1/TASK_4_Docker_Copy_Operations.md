------------------------------

- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# TASK 4: Docker Copy Operations

## Requirements

The Nautilus DevOps team possesses confidential data on App Server 3 in the Stratos Datacenter. A container named ubuntu_latest is running on the same server.



Copy an encrypted file /tmp/nautilus.txt.gpg from the docker host to the ubuntu_latest container located at /opt/. Ensure the file is not modified during this operation.

------------------------------

## Steps

Login to the App Server and switch to root. 
For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)

```bash
ssh banner@stapp03
The authenticity of host 'stapp03 (10.244.164.24)' can't be established.
ED25519 key fingerprint is SHA256:e4smARhsDE4tbIGEp0r6Ajvb590ME98NNq1Yw+Fv3pE.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'stapp03' (ED25519) to the list of known hosts.
banner@stapp03's password: 
[banner@stapp03 ~]$ sudo su -

******* 
```

Check for any running container.

```bash
[root@stapp03 ~]# docker ps -a
CONTAINER ID   IMAGE     COMMAND       CREATED         STATUS         PORTS     NAMES
065615dca527   ubuntu    "/bin/bash"   2 minutes ago   Up 2 minutes             ubuntu_latest
```

Copy the specified file onto the container's directory.

```bash
[root@stapp03 ~]# docker cp /tmp/nautilus.txt.gpg ubuntu_latest:/opt/
Successfully copied 2.05kB to ubuntu_latest:/opt/

```

Verify.

```bash
[root@stapp03 ~]# docker exec ubuntu_latest  ls -ltr /opt/ 
total 4
-rw-r--r-- 1 root root 105 Dec  7 09:01 nautilus.txt.gpg
[root@stapp03 ~]# 
```


------------------------------

## Resources
