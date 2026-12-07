------------------------------

- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

#Lab 003: Create a Docker Image From Container

## Requirements

One of the Nautilus developer was working to test new changes on a container. He wants to keep a backup of his changes to the container. A new request has been raised for the DevOps team to create a new image from this container. Below are more details about it:


a. Create an image blog:nautilus on Application Server 3 from a container ubuntu_latest that is running on same server.

------------------------------

## Steps

Login to the app server and switch to root. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)

```bash
ssh banner@stapp03
sudo su -
********** 
```

Check the running container/s and the current image/s.

```bash
[root@stapp03 ~]# docker images
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
ubuntu       latest    5460c829cde1   56 years ago   102MB

[root@stapp03 ~]# docker ps -a
CONTAINER ID   IMAGE     COMMAND       CREATED         STATUS         PORTS     NAMES
f8da5f7ecaa9   ubuntu    "/bin/bash"   4 minutes ago   Up 4 minutes             ubuntu_latest
```

Create the image from the container.

```bash
[root@stapp03 ~]# docker commit ubuntu_latest blog:nautilus
sha256:062364ed8a28c2b9600d7f86828a283a2f82b0e6d94b1928082e63dc5c00b9fd

```

Verify.

```bash
[root@stapp03 ~]# docker ps -a
CONTAINER ID   IMAGE     COMMAND       CREATED         STATUS         PORTS     NAMES
f8da5f7ecaa9   ubuntu    "/bin/bash"   5 minutes ago   Up 5 minutes             ubuntu_latest
[root@stapp03 ~]# docker images
REPOSITORY   TAG        IMAGE ID       CREATED          SIZE
blog         nautilus   062364ed8a28   12 seconds ago   147MB
ubuntu       latest     5460c829cde1   56 years ago     102MB
```


------------------------------

## Resources
