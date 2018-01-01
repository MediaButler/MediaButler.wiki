# Configuration

After installing the bot, starting it and inviting it to your discord server. You should check the configuration dir and find another file outside of default.json, this will be your server id followed by .json.

The file will contain all the variables that are configurable. Filled out would look something like this:

    {
        "prefix": "!",
        "type": "private",
        "uuidv4": "", // Left blank here, made when bot joins server.
        "logchannel": "",
        "omdb_apikey": "", // Left blank here, is included with default configuration.
        "thetvdb": {
            "url": "", // Left blank here. Is not used internally yet. Safe to leave blank.
            "apikey": "" // Left blank here, is included with default configuration.
        },
        "tautulli": {
            "url": "http://127.0.0.1:8181/tautulli",
            "apikey": ""
        },
        "sonarr": {
            "url": "http://127.0.0.1:8686/sonarr",
            "apikey": "",
            "defaultProfile": "HDTV-720p",
            "defaultRootPath": "/mnt/media/TV"
        },
        "radarr": {
            "url": "http://127.0.0.1:7878/radarr",
            "apikey": "",
            "defaultProfile": "HD-720p",
            "defaultRootPath": "/mnt/media/FILM"
        },
        "lidarr": {
            "url": "",
            "apiley": "",
            "defaultProfile": "",
            "defaultRootPath": ""
        },
        "synclounge": {
            "serverurl": "https://eu1.synclounge.tv",
            "appurl": "http://app.synclounge.tv/slweb"
        },
        "plex": {
            "url": "http://127.0.0.1:32400",
            "token": "" // This field is filled in by !plex config as requires PIN authentication.
        }
    }