# Docker Installation

Docker image created for the [MediaButler](https://github.com/MediaButler/MediaButler) project. A restart of the container will pull down the Git repository to ensure that the container is kept up to date.

This app requires that you have your own Discord Server that you can create a new app for. The TOKEN utilized by the container is from the process of setting up the MediaButler app with your Discord Server. Instructions for doing this can be found [HERE](https://github.com/MediaButler/MediaButler/wiki/Install:Discord).

### Usage
#### Standard Container
```
docker create \
  --name=mediabutler \
  --restart=on-failure \
  -e TOKEN=<discord token> \
  -e PREFIX=<command prefix> \
  -e CONFIG_PATH=<app data path> \
  mediabutler/mediabutler
```

#### Docker Compose
1. Create directory for this Docker Compose container
  1. IE: `/var/lib/docker/MediaButler`
1. Move into that dir: `cd /var/lib/docker/MediaButler`
1. Create `docker-compose.yml` file
1. Run: `docker-compose up -d`

##### Example docker-compose.yml file
```
version: "3.4"
services:

  mediabutler:
    image: mediabutler/mediabutler
    container_name: mediabutler
    restart: on-failure
    volumes:
      - /home/mediabutler/config/settings.sqlite:/opt/MediaButler/settings.sqlite:rw
    environment:
      - TOKEN=XXXXXXXXXXXXXXXXXXXXXXX
      - PREFIX=!
      - CONFIG_PATH=/config
```

The `version` you use for the docker-compose.yml file is dependent upon the version of Docker you have installed. More info on that can be found [HERE](https://github.com/docker/compose/releases "Docker Compose versions")

### Parameters
* `--name` - The name of the container - Call it whatever you want.
* `--restart=on-failure` Container restart mode - Docker attempts to restarts the container if the container returns a non-zero exit code. More info [HERE](https://docs.docker.com/engine/admin/start-containers-automatically/ "HERE") on container restart policies.
* `-e TOKEN` - Your Discord token - This is needed for the bot to work with your Discord Server.
* `-e PREFIX` The command prefix character - This is what you want to prefix the commands for the bot, IE: !, ?, +, -, >, etc.
* `-e CONFIG_PATH` - App data path for persistently storing the settings, IE: `/config`.

### Info
* To monitor the logs of the container in realtime `docker logs -f mediabutler`.


## THIS SHOULD NOW BE SOLVED
If you have issues now when trying to update a setting via Discord, IE:
```
Unable to update: SQLITE_CANTOPEN: unable to open database file
Unable to update: SQLITE_READONLY: attempt to write a readonly database
```

Try deleting your `settings.sqlite` file and restarting the container.

### Persistent config issue
Right now, the settings.sqlite file is not persistent through container destruction and recreation, or the use of Docker-Compose.

If you do this, it works (This example uses /home/mediabutler/config for the app data directory, so update accordingly):

1. Create container
1. Start container
1. It generates healthy settings.sqlite
1. Copy that settings.sqlite from the container to the app data dir:
   1. `docker cp mediabutler:/opt/MediaButler/settings.sqlite /home/mediabutler/config/settings.sqlite`
1. Stop and remove the container
1. Create the container again, but with:
   1. `-v /home/mediabutler/config/settings.sqlite:/opt/MediaButler/settings.sqlite:rw`
1. Set a config item, IE: plexpy url
1. Stop and remove container
1. Create the container again with:
   1. `-v /home/mediabutler/config/settings.sqlite:/opt/MediaButler/settings.sqlite:rw`
1. Start container
1. Check settings by issuing the `!set` command and check the container logs. You should see that the plexpy url item remains
1. Proceed to configure all other settings

We have an open issue to try and address this, but this is the only way around this for right now.

### Shell access
`/bin/sh` access is available if you need it by exec'ing to the container:
```
docker exec -it mediabutler /bin/sh
```