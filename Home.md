# Config Example

## Backup Levels and intervals

Set by `retain <level> <number of backups>`

Default: Backs up hourly, daily, weekly, monthly

```
retain  hourly  24
retain  daily 7
retain  weekly  4
retain  monthly 12
```

## Target snapshot directory

Set by `snapshot_root`

Default: bound to `backups` in docker-compose

```
snapshot_root /var/rsnapshot/
```

## Backup source locations

### localhost

You can add host directories by `volumes` in the docker-compose file

Set by `backup <location> localhost/`

You will find backups in `backups/hourly.0/localhost/`

### remote host via ssh

Set by `backup <user>@<host>:<location> <host>/`

You will find backups in `backups/hourly.0/<host>/`

# Backing up

## Using docker-compose.yml

`docker-compose up` runs `rsnapshot hourly`

`RSNAPSHOT_LEVEL=daily docker-compose up` will run `rsnapshot daily`

** `RSNAPSHOT_LEVEL` is not implemented yet

## Using docker


- Copy rsnapshot.conf from build/rsnapshot.conf
and add backup location like
```
backup user@192.168.0.100:/etc/ remote-server/
```

- Create a rsa key as `.ssh/id_rsa` and register the public key to the remote server

- run docker by
```
docker run\
  --name rsnapshot\
  --rm\
  -v /etc/passwd:/etc/passwd:ro\
  -v /etc/group:/etc/group:ro\
  -v $HOME/.ssh/id_rsa:$HOME/.ssh/id_rsa:ro\
  -v ./backups:/var/rsnapshot\
  -u $UID:$GID\
  -w $HOME\
  -e "BACKUP_DIRECTORIES=       kennyhyun@192.168.0.100:/etc/cron.d server/
        kennyhyun@192.168.0.100:/etc/fonts  server/"\
  kennyhyun/alpine-rsnapshot\
  rsnapshot daily
```



# See also

http://rsnapshot.org/rsnapshot/docs/docbook/rest.html