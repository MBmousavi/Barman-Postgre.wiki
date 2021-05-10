## Introduction
Barman (Backup and Recovery Manager) is an open-source administration tool for disaster recovery of PostgreSQL servers written in Python. It allows your organisation to perform remote backups of multiple servers in business critical environments to reduce risk and help DBAs during the recovery phase.

In this article we're going to deploy this architecture:

<img src="https://user-images.githubusercontent.com/38520491/117682391-3f639b00-b1c8-11eb-9197-1c6867c54252.png" eight="60%" width="60%">

We have 2 Vms. one of them running postgre container and the other is barman VM.

![b1](https://user-images.githubusercontent.com/38520491/117684332-23f98f80-b1ca-11eb-9773-d41f9a7bbd37.png)

***
## Configuration 

Connect to the Barman VM vai SSH and install `barman` package:

`apt install barman`

Process to create a password for `barman` user. You also will be able to don't do this and copy paste `postgre` user SSH public key to `authorized_key` of `Barman` user in Barman VM. 

`passwd barman`

The default (global) `barman` config file is `/etc/barman.conf`. In this file there is a variable called `barman_home`. The default path is `/var/lib/barman`. If you want to store backups and WALs somewhere else, feel free to change it. In our scenario it's `/backup/barman`.

Don't forget about creating directory and it's ownership:

`cd /backup && mkdir barman && chown barman: barman`

After changing this variable, change the default home directory of `barman` in `passwd` file with `usermod` command:

`usermod -d /backup/barman barman`  


`vim /etc/barman.conf`

`barman_home = /backup/barman`

`retention_policy = REDUNDANCY 4`

`docker exec postgres`

`apt install barman-cli openssh-client`

`su - postgres`

`ssh-keygen`

`ssh-copy-id barman@172.16.50.221 -p 8443`

`createuser -s -P barman`

`createuser -P --replication streaming_barman`

`vim postgre.conf`

```
wal_level = 'replica'
max_wal_senders = 10
max_replication_slots = 10
archive_mode = on
archive_command = 'barman-wal-archive -U barman 172.16.50.221 pg2 %p'
```

`vim pg_hb1.conf`

```
host    replication     streaming_barman 172.16.50.221/32       trust
```

`vim /etc/barman.d/pg.conf`

```
pg]
conninfo = host=172.16.50.220 user=barman dbname=zarinmarket
streaming_conninfo = host=172.16.50.220 user=streaming_barman dbname=zarinmarket
backup_method = postgres
streaming_archiver = on
archiver = on
slot_name = barman
create_slot = auto
max_wal_size = 32MB
```

`vim .pgpass`

```
172.16.50.220:5432:*:barman:barman
172.16.50.220:5432:*:streaming_barman:barman
```
***
