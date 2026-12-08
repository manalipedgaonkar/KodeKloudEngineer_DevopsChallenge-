------------------------------

- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# Lab 004: Save, Load and Transfer Docker Image

## Requirements
One of the DevOps team members was working on to create a new custom docker image on App Server 1 in Stratos DC. He is done with his changes and image is saved on same server with name demo:nautilus. Recently a requirement has been raised by a team to use that image for testing, but the team wants to test the same on App Server 3. So we need to provide them that image on App Server 3 in Stratos DC.


a. On App Server 1 save the image demo:nautilus in an archive.


b. Transfer the image archive to App Server 3.


c. Load that image archive on App Server 3 with same name and tag which was used on App Server 1.


Note: Docker is already installed on both servers; however, if its service is down please make sure to start it.

------------------------------

## Steps


Login to the app server 1 and switch to root. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)


```bash
ssh tony@stapp01
sudo su -
*********
```

Check the docker images. 

```bash
[tony@stapp01 ~]$ docker images
REPOSITORY   TAG        IMAGE ID       CREATED         SIZE
demo         nautilus   d5b14625003d   4 minutes ago   147MB
ubuntu       latest     5460c829cde1   56 years ago    102MB
```

Save the image in an archive file and then verify.

```bash
[tony@stapp01 ~]$ docker save -o /tmp/demo.tar demo:nautilus
```

```bash
[tony@stapp01 ~]$  ls -la /tmp/ | grep tar
-rw-------  1 tony tony 158663680 Dec  8 07:52 demo.tar 
```

Use SCP to copy the file to app server 3. Note that you may get permission issues if you copy the tar file to some directories in the app server 3. To prevent this, use the /tmp directory as the destination. 

```bash
[tony@stapp01 ~]$  ls -la /tmp/ | grep tar
-rw-------  1 tony tony 158663680 Dec  8 07:52 demo.tar
```

Open a second tab, login to the app server 3, and switch to root. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)


```bash
sshpass -p  '**********' ssh -o StrictHostKeyChecking=no banner@172.16.238.12
sudo su -
**********
```


Confirm that the file is copied onto the /tmp directory. 

```bash
[banner@stapp03 ~]$ ls -al /tmp | grep tar
-rw-------  1 banner banner 158663680 Dec  8 07:53 demo.tar
```

Load the image from the archive file. 

```bash
[banner@stapp03 ~]$ docker load -i /tmp/demo.tar 
3c7800c452bd: Loading layer    113MB/113MB
2faec1a7ba56: Loading layer  10.24kB/10.24kB
d117a96bc2f6: Loading layer  45.61MB/45.61MB
Loaded image: demo:nautilus
```

Verify by checking the images. Make sure it has the same image name and tag. 

```bash

[banner@stapp03 ~]$ docker images
REPOSITORY   TAG        IMAGE ID       CREATED          SIZE
demo         nautilus   d5b14625003d   15 minutes ago   147MB
[banner@stapp03 ~]$ 
```


------------------------------

## Resources
