
- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# Lab 001: Create a User

## Requirements

Create a user named james on App server 1 within the Stratos Datacenter.
Assign a unique UID 1714 and designate the home directory as ** /var/www/james **.

------------------------------

## Steps


Login to the app server and switch to root. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)


```bash
ssh tony@stapp01
sudo su -
**********  
```

Create the user based on the requirements.

```bash
useradd -u 1714 -d /var/www/james james
```

Verify.

```bash
id james
grep james /etc/passwd 
```

------------------------------
