------------------------------

- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# Lab001: Pull Docker Image

## Requirements

Nautilus project developers are planning to start testing on a new project. As per their meeting with the DevOps team, they want to test containerized environment application features. As per details shared with DevOps team, we need to accomplish the following task:


a. Pull busybox:musl image on App Server 2 in Stratos DC and re-tag (create new tag) this image as busybox:news.

------------------------------

## Steps

Login to the App server 2. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)

```bash
ssh steve@stapp02
sudo su -
```

Check the current docker images. Pull the image then verify.
```bash
[steve@stapp02 ~]$ docker images
REPOSITORY   TAG       IMAGE ID   CREATED   SIZE
[steve@stapp02 ~]$ docker pull busybox:musl 
musl: Pulling from library/busybox
2013d9003084: Pull complete 
Digest: sha256:80e38f9a1b39188b8bdb28879178edb322a4402b081a9aedda1924609decd6f6
Status: Downloaded newer image for busybox:musl
docker.io/library/busybox:musl
[steve@stapp02 ~]$ docker images
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
busybox      musl      cf45b89a82fa   6 months ago   1.53MB

```

Tag the image. Verify.

```bash
[steve@stapp02 ~]$ docker tag busybox:musl busybox:news
[steve@stapp02 ~]$ docker images
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
busybox      musl      cf45b89a82fa   6 months ago   1.53MB
busybox      news      cf45b89a82fa   6 months ago   1.53MB
[steve@stapp02 ~]$ 
```


------------------------------

## Resources
