`apt install barman barman-cli`

`passwd barman`

`mkdir barman && chown barman: barman`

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