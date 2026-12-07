------------------------------

- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# Lab 002: Docker Update Permissions

## Requirements


One of the Nautilus project developers need access to run docker commands on App Server 1. This user is already created on the server. Accomplish this task as per details given below:



User jim is not able to run docker commands on App Server 1 in Stratos DC, make the required changes so that this user can run docker commands without sudo.

------------------------------

## Steps


Login to the app server 1 and switch to root. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)


```bash
ssh tony@stapp01
sudo su -
***********  
```

Check if docker group exists and which users are added as members.

```bash
[root@stapp01 ~]# sudo getent group docker
docker:x:995:tony
```

Add the user **jim** and verify. 

```bash
[root@stapp01 ~]# sudo usermod -aG docker jim
[root@stapp01 ~]# sudo getent group docker
docker:x:995:tony,jim
```

Switch to user **jim** and check if you can run docker commands.
 
```bash
[root@stapp01 ~]# su - jim
[jim@stapp01 ~]$ docker --version
Docker version 19.03.15, build 99e3ed8919
[jim@stapp01 ~]$ 
[jim@stapp01 ~]$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
[jim@stapp01 ~]$ 
[jim@stapp01 ~]$ docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES 
```


------------------------------

## Resources
