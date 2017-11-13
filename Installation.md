### Things you will need

1) PleX installation with all the trimmings, as this is more of a proof of concept project right now, the idea is to get as many things "working" as we can, we expect you will have setups similar to ours, or at least the features you intend to use.

It currently works using API's from:

TheTVDb, TheMovieDb, Sonarr, Lidarr, PlexPy
This list will continue to grow. This page may not.

2) Discord App Id + Bot login (https://discordapp.com/developers/applications/me)
3) nodejs, npm.
4) clone of this repository


### Shut up, tell me what to do.
    git clone https://github.com/MediaButler/MediaButler.git
    cd MediaButler
    cp settings.example.json settings.json
    cp apiauth.example.json apiauth.json
    nano settings.json
    nano apiauth.json
    npm install
    node app.js

invite bot to your server
    https://discordapp.com/oauth2/authorize?&client_id=<DISCORD_APP_ID>&scope=bot&permissions=0

say .help
If you run into issues, please check us on our discord (see README.md) and someone should be able to help you.