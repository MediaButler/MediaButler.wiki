## Installing MediaButler

Installation of this bot can feel a little complex, it's intention is to connect to a lot of other apps that you are likely running, so every app will need to be configured. Plus there's Discord, TVDB and TMDB to contend with. 

Since these subjects are covered deeper in other topics, we will keep this quite simple so you can get to the stages where they are relevant.

### Basic Installation
    git clone https://github.com/MediaButler/MediaButler.git
    cd MediaButler
    cp settings.example.json settings.json
    npm install

### Next steps
Then invite bot to your server
`https://discordapp.com/oauth2/authorize?&client_id=<DISCORD_APP_ID>&scope=bot&permissions=0`

Replace `<DISCORD_APP_ID>` with the App ID from the [Install:Discord](https://github.com/MediaButler/MediaButler/wiki/Install:Discord) page

### Starting the bot
To start the bot it's quite simple just run

    npm start

The application runs in the foreground, so we would recommend something like screen to allow you to run it in the background.

## Docker
Docker image created for the [MediaButler](https://github.com/MediaButler/MediaButler "MediaButler GitHub") project. A restart of the container will pull down the Git repository to ensure that the container is kept up to date.

This app requires that you have your own Discord Server that you can create a new app for. The TOKEN utilized by the container is from the process of setting up the MediaButler app with your Discord Server. Instructions for doing this can be found [HERE](https://github.com/MediaButler/MediaButler/wiki/Install:Discord "HERE").

### Usage
```
docker create \
  --name=mediabutler \
  --restart=on-failure \
  -e TOKEN=<discord token> \
  -e PREFIX=<command prefix> \
  tronyx/docker-mediabutler
```

### Parameters
* `--name` - The name of the container - Call it whatever you want.
* `--restart=on-failure` Container restart mode - Docker attempts to restarts the container if the container returns a non-zero exit code. More info [HERE](https://docs.docker.com/engine/admin/start-containers-automatically/ "HERE") on container restart policies.
* `-e TOKEN` - Your Discord token - This is needed for the bot to work with your Discord Server.
* `-e PREFIX` The command prefix character - This is what you want to prefix the commands for the bot, IE: !help, ?help, +help, -help, >help, etc.

### Info
* To monitor the logs of the container in realtime `docker logs -f mediabutler`.

If you run into issues, please check us on our discord (see README.md) and someone should be able to help you.