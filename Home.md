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

- After cloning this repo, run `init.sh`
- edit rsnapshot.conf 
- `docker-compose up` runs `rsnapshot hourly`
- `RSNAPSHOT_LEVEL=daily docker-compose up` will run `rsnapshot daily`

** `RSNAPSHOT_LEVEL` is not implemented yet

## Using docker

Save the following into a file and run periodically

`run.sh`

```sh
#!/bin/bash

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
  rsnapshot $1
```

You can run as a cron job

```
run.sh daily
run.sh weekly
```

# See also

http://rsnapshot.org/rsnapshot/docs/docbook/rest.html