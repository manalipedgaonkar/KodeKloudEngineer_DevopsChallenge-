## 3.2 Docker Volumes Mapping
The Nautilus DevOps team is testing applications containerization, which is supposed to be migrated on docker container-based environments soon. In today's stand-up meeting one of the team members has been assigned a task to create and test a docker container with certain requirements. Below are more details:


a. On App Server  2 in Stratos DC pull nginx image (preferably latest tag but others should work too).


b. Create a new container with name cluster from the image you just pulled.


c. Map the host volume /opt/devops with container volume /tmp. There is an sample.txt file present on same server under /tmp; copy that file to /opt/devops. Also please keep the container in running state.

---

Check the existing docker images:
```bash
$ sudo su -
$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
```

Pull the required image:
```bash
$ docker pull nginx:latest
```

Copy sample.txt file to the /opt/dba directory:
```bash
$ cp /tmp/sample.txt /opt/devops/
```

Run the container with volume mapping:
```bash
[root@stapp02 ~]# docker run -d --name cluster -v /opt/devops:/tmp nginx:latest
e0b126cef0b44fb1ca2c8d3cd60d4f68fd6d57b8e4855062ea6a39249cdf7580
```

Check the active containers and verify:
```bash
[root@stapp02 ~]# docker exec -it cluster ls -ltr /tmp
total 4
-rw-r--r-- 1 root root 23 Dec  8 06:44 sample.txt
```
✅
