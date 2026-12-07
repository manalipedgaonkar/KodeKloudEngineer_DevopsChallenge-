------------------------------

- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# TASK 119: Pull Docker Image

## Requirements

Nautilus project developers are planning to start testing on a new project. As per their meeting with the DevOps team, they want to test containerized environment application features. As per details shared with DevOps team, we need to accomplish the following task:

a. Pull busybox:musl image on App Server 3 in Stratos DC and re-tag (create new tag) this image as busybox:blog.

------------------------------

## Steps

Login to the App server 3. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)

```bash
sshpass -p  'xxxxxxxxxxx' ssh -o StrictHostKeyChecking=no banner@172.16.238.12
sudo su -
```

Check the current docker images. Pull the image then verify.
```bash
Step 2 — Install Required Packages
Update the system first:

yum clean all
Press enter or click to view image in full size

Install Dependencies:

sudo yum install -y yum-utils device-mapper-persistent-data lvm2
Press enter or click to view image in full size

Step 3 — Add Docker CE Repository
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
Press enter or click to view image in full size

Step 4 — Install Docker CE
sudo yum install -y docker-ce docker-ce-cli containerd.io
Press enter or click to view image in full size

Step 5 — Install Docker Compose
Old Python-based compose is often needed:

sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" \
  -o /usr/local/bin/docker-compose
Press enter or click to view image in full size

Make it executable:

sudo chmod +x /usr/local/bin/docker-compose
Press enter or click to view image in full size

Step 6 — Start & Enable Docker Service
Start Docker:

sudo systemctl start docker
Enable Docker on boot:

sudo systemctl enable docker
Check status:

sudo systemctl status docker
Press enter or click to view image in full size

Not :

docker-compose - version
-bash: docker-compose: command not found
Recommended fix — remove the broken binary and install docker-compose using pip3
This avoids library-compatibility problems and gives a script that works reliably.

# 1. Install EPEL and Python3/pip3
sudo yum install -y epel-release
sudo yum install -y python3 python3-pip
# 2. Remove the broken PyInstaller binary to avoid confusion
sudo rm -f /usr/local/bin/docker-compose /usr/bin/docker-compose
# 3. Install docker-compose via pip3 system-wide
sudo pip3 install --upgrade docker-compose
# pip3 typically installs the script to /usr/local/bin/docker-compose
# ensure it's executable and available from /usr/bin (some images don't have /usr/local/bin in PATH)
sudo ln -sf /usr/local/bin/docker-compose /usr/bin/docker-compose
# 4. Verify
which docker-compose || echo "docker-compose not in PATH, but test full path"
/usr/bin/docker-compose --version
```




------------------------------

## Resources
