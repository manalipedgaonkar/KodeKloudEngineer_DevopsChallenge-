### 4.2 Resolve Docker Compose Issues

The Nautilus DevOps team is working to deploy one of the applications on `App Server 3` in `Stratos DC`. Due to a misconfiguration in the docker compose file, the deployment is failing. We would like you to take a look into it to identify and fix the issues. More details can be found below:
1. `docker-compose.yml` file is present on `App Server 3` under `/opt/docker` directory.
2. Try to run the same and make sure it works fine.
3. Please do not change the `container names` being used. Also, do not update or alter any other valid config settings in the compose file or any other relevant data that can cause app failure.
`Note`: Please note that once you click on `FINISH` button all existing running/stopped containers will be destroyed, and your compose will be run.

---

Switch to root, change directory to /opt/docker/ and list files:
```bash
$ sudo su -
$ cd /opt/docker/ && ls -l
total 8
drwxrwxrwx 2 root root 4096 Nov 27 18:45 app
-rw-r--r-- 1 root root  265 Nov 27 18:43 docker-compose.yml
```

Show the docker-compose.yml file:
```bash
$ cat docker-compose.yml 
version: '1'
services:
    web:
        build: ./app
        container_name: python
        ports:
            - "5000:5000"
        volume:
            - ./app:/code
        depends:
            - redis
    redis:
        build: redis
        container_name: redis
```

Run containers using docker-compose up command:
```bash
$ docker-compose up 
ERROR: Version in "./docker-compose.yml" is invalid. You might be seeing this error because you're using the wrong Compose file version. Either specify a supported version (e.g "2.2" or "3.3") and place your service definitions under the `services` key, or omit the `version` key and place your service definitions at the root of the file to use version 1.
For more on the Compose file format versions, see https://docs.docker.com/compose/compose-file/
```

Fix the docker-compose.yml file:
```bash
$ cat > docker-compose.yml 
version: '3'
services:
    web:
        build: ./app
        container_name: python
        ports:
            - "5000:5000"
        volumes:
            - ./app:/code
        depends_on:
            - redis
    redis:
        image: redis
        container_name: redis
```

Run containers using docker-compose up command and new file, then verify:
```bash
$ docker-compose up -d
$ docker ps
CONTAINER ID   IMAGE        COMMAND                  CREATED              STATUS              PORTS                    NAMES
d4b2aa8d4177   docker_web   "/bin/sh -c 'python …"   About a minute ago   Up About a minute   0.0.0.0:5000->5000/tcp   python
262c2c2f805b   redis        "docker-entrypoint.s…"   About a minute ago   Up About a minute   6379/tcp                 redis
```
✅
