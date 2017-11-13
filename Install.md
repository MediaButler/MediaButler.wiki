### Installing MediaButler

Installation of this bot can feel a little complex, it's intention is to connect to a lot of other apps that you are likely running, so every app will need to be configured. Plus there's Discord, TVDB and TMDB to contend with. 

Since these subjects are covered deeper in other topics, we will keep this quite simple so you can get to the stages where they are relevant.

### Basic Installation
    git clone https://github.com/MediaButler/MediaButler.git
    cd MediaButler
    cp settings.example.json settings.json
    cp apiauth.example.json apiauth.json
    npm install

### Next steps
Follow instructions located at each individual section, requirements for basic commands are Discord, TVDb, TMDb. The rest are optional if you don't plan to use them.

Then invite bot to your server
`https://discordapp.com/oauth2/authorize?&client_id=<DISCORD_APP_ID>&scope=bot&permissions=0`

Replace `<DISCORD_APP_ID>` with the App ID from the Install:Discord page

### Starting the bot
To start the bot it's quite simple just run

    npm start

The application runs in the foreground, so we would recommend something like screen to allow you to run it in the background.

If you run into issues, please check us on our discord (see README.md) and someone should be able to help you.