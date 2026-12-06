------------------------------

- [Requirements](#requirements)
- [Steps](#steps)
- [Resources](#resources)

------------------------------

# Lab 015: Linux TimeZones Setting

## Requirements

In the daily standup, it was noted that the timezone settings across the Nautilus Application Servers in the Stratos Datacenter are inconsistent with the local datacenter's timezone, currently set to America/Los_Angeles.



Synchronize the timezone settings to match the local datacenter's timezone (America/Los_Angeles).
------------------------------

## Steps


Login to the App server 1 and switch to root. For the server credentials, check out the [Project Nautilus documentation.](https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus)


```bash
ssh steve@stapp02
The authenticity of host 'stapp02 (10.244.234.201)' can't be established.
ED25519 key fingerprint is SHA256:UUGwv+NdnT14eaDWfA4kodyzP19zSII0Qjtb7PC/0UA.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'stapp02' (ED25519) to the list of known hosts.
steve@stapp02's password: 
sudo su -
*****  
```
```bash
[steve@stapp02 ~]$ timedatectl
               Local time: Sun 2026-12-06 08:55:19 UTC
           Universal time: Sun 2026-12-06 08:55:19 UTC
                 RTC time: n/a
                Time zone: Etc/UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: n/a
          RTC in local TZ: no
```

Search for the timezone. 

```bash
[banner@stapp03 ~]$ timedatectl list-timezones | grep -i America| grep -i Los_Angeles
America/Los_Angeles
```

Fix the timezone. 

```bash
[root@stapp01 ~]# timedatectl set-timezone America/Los_Angeles
[root@stapp01 ~]# timedatectl 
               Local time: Sun 2026-12-06 00:56:31 PST
           Universal time: Sun 2026-12-06 08:56:31 UTC
                 RTC time: n/a
                Time zone: America/Los_Angeles (PST, -0800)
System clock synchronized: yes
              NTP service: n/a
          RTC in local TZ: no
```

Repeat same steps on App server 2 and 3.


------------------------------

## Resources
