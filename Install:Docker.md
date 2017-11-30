# Docker Installation

Docker image created for the [MediaButler](https://github.com/MediaButler/MediaButler) project. A restart of the container will pull down the Git repository to ensure that the container is kept up to date.

This app requires that you have your own Discord Server that you can create a new app for. The TOKEN utilized by the container is from the process of setting up the MediaButler app with your Discord Server. Instructions for doing this can be found [HERE](https://github.com/MediaButler/MediaButler/wiki/Install:Discord).

### Usage
```
docker create \
  --name=mediabutler \
  --restart=on-failure \
  -e TOKEN=<discord token> \
  -e PREFIX=<command prefix> \
  mediabutler/mediabutler
```

### Parameters
* `--name` - The name of the container - Call it whatever you want.
* `--restart=on-failure` Container restart mode - Docker attempts to restarts the container if the container returns a non-zero exit code. More info [HERE](https://docs.docker.com/engine/admin/start-containers-automatically/ "HERE") on container restart policies.
* `-e TOKEN` - Your Discord token - This is needed for the bot to work with your Discord Server.
* `-e PREFIX` The command prefix character - This is what you want to prefix the commands for the bot, IE: !, ?, +, -, >, etc.

### Info
* To monitor the logs of the container in realtime `docker logs -f mediabutler`.

### Persistent config issue
* Right now, the settings.sqlite file is not persistent through container destruction and recreation, or the use of Docker-Compose.

* If you do this, it works:
```
1. Create container
2. Start container
3. It generates healthy settings.sqlite
4. Copy that settings.sqlite from the container to /home/mediabutler/config/settings.sqlite
5. Stop and remove the container
6. Create the container again, but with -v /home/mediabutler/config/settings.sqlite:/opt/MediaButler/settings.sqlite:rw
7. Set a config item, IE: plexpy url
8. Stop and remove container
9. Create the container again with -v /home/mediabutler/config/settings.sqlite:/opt/MediaButler/settings.sqlite:rw
10. Start container
11. Check settings, plexpy url item remains
12. Proceed to configure all other settings
```
* We have an open issue to try and address this, but this is the only way around this for right now.