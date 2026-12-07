------------------------------

- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# Lab 005: Docker Container Issue

## Requirements

An issue has arisen with a static website running in a container named nautilus on App Server 1. To resolve the issue, investigate the following details:



Check if the container's volume /usr/local/apache2/htdocs is correctly mapped with the host's volume /var/www/html.

Verify that the website is accessible on host port 8085 on App Server 1. Confirm that the command curl http://localhost:8085/ works on App Server 1.

------------------------------

## Steps

Login to the app server 1 and switch to root. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)


```bash
ssh tony@stapp01
sudo su -
**********  
```

Check the running container and the logs for that container. 

```bash
[root@stapp01 ~]# docker ps -a
CONTAINER ID   IMAGE     COMMAND              CREATED         STATUS                     PORTS     NAMES
167c19acffb9   httpd     "httpd-foreground"   3 minutes ago   Exited (0) 3 minutes ago             nautilus

[root@stapp01 ~]# docker logs nautilus
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.18.0.2. Set the 'ServerName' directive globally to suppress this message
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.18.0.2. Set the 'ServerName' directive globally to suppress this message
[Mon Jul 31 13:58:17.802472 2023] [mpm_event:notice] [pid 1:tid 140664808155008] AH00489: Apache/2.4.57 (Unix) configured -- resuming normal operations
[Mon Jul 31 13:58:17.802591 2023] [core:notice] [pid 1:tid 140664808155008] AH00094: Command line: 'httpd -D FOREGROUND'
[Mon Jul 31 13:58:17.868002 2023] [mpm_event:notice] [pid 1:tid 140664808155008] AH00492: caught SIGWINCH, shutting down gracefully 
```

We can search online and learn more about this error, or we could simply delete the existing container and run a new container with the exposed ports and correct volume mapping.

```bash
[root@stapp01 ~]# docker stop nautilus
nautilus

[root@stapp01 ~]# docker rm nautilus
nautilus

[root@stapp01 ~]# docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES 
```

```bash
 docker run -d --name nautilus -v /var/www/html:/usr/local/apache2/htdocs -p 8085:80 httpd:latest
[root@stapp01 ~]# docker ps -a
CONTAINER ID   IMAGE          COMMAND              CREATED         STATUS         PORTS                                   NAMES
2bbeded18614   httpd:latest   "httpd-foreground"   5 seconds ago   Up 4 seconds   0.0.0.0:8085->80/tcp, :::8085->80/tcp   nautilus
```

Verify.

```bash
[root@stapp01 ~]# curl http://localhost:8085/
Welcome to xFusionCorp Industries! 
```


------------------------------

## Resources
