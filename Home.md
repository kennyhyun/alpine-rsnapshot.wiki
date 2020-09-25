# Example Configs (using docker-compose.yml)

## Backup Levels and intervals

Set by `retain <level> <number of backups>`

Default: Backs up hourly, daily, weekly, monthly

## Target snapshot directory

Set by `snapshot_root`

Default: `backups`

## Backup items

### localhost

You can add host directories by `volumes` in the docker-compose file

Set by `backup <location> localhost/`

You will find backups in `backups/hourly.0/localhost/`

### remote host via ssh

Set by `backup <user>@<host>:<location> <host>/`

You will find backups in `backups/hourly.0/<host>/`

## Backing up

`docker-compose up` runs `rsnapshot hourly`

`RSNAPSHOT_LEVEL=daily docker-compose up` will run `rsnapshot daily`


# Example Config (using docker)


- Copy rsnapshot.conf from build/rsnapshot.conf
and add backup location
  - `backup remote-server:/etc/ remote-server/`
- Create a rsa key as `.ssh/id_rsa` and register the public key to the remote server
- Create setup file as `.ssh/config`
```
Host remote-server
  User user
  HostName 192.168.0.100
```

- run docker by
```
docker run\
  -v /etc/passwd:/etc/passwd:ro\
  -v /etc/group:/etc/group:ro\
  -v ./.ssh/id_rsa:$HOME/.ssh/id_rsa:ro\
  -v ./.ssh/config:$HOME/.ssh/config:ro\
  -v ./rsnapshot.conf:/etc/rsnapshot.conf:ro\
  -v ./backups:/var/snapshot
  -u $UID:$GID\
  -w $HOME
  kennyhyun/alpine-rsnapshot
  rsnapshot daily
```

