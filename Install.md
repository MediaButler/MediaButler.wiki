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

## Docker Installation

Please see the [Install:Docker](https://github.com/MediaButler/MediaButler/wiki/Install:Docker) wiki page

## Support

Support is available at the [Support](https://github.com/MediaButler/MediaButler/wiki/Support) wiki page