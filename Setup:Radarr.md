# Radarr Setup

Table of contents:
1. [Introduction](#introduction)
2. [Getting the Information I need](#getting-the-information-i-need)
3. [Setting the bot](#setting-the-bot)
4. [So what now?](#so-what-now)

## Introduction

To setup Radarr to work on certain commands (like. addfilm) we must configure MediaButler with some information.
MediaButler requires the following information to act correctly:

* URL
* ApiKey
* DefaultProfileId
* DefaultRootPath

Otherwise you will end up with an error that looks something like this:
![radarr-addfilm-fail](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/radarr/radarr-addfilm-fail.png)

## Getting the Information I need

Getting the URL from Radarr is relatively easy, it can be built from the information provided in this screen:
![radarr-settings-general](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/radarr/radarr-settings-general.png)

From this, we can take our URL to be `http://127.0.0.1:7878/radarr` and our apikey to be `29ad92751c8a4debba7f61e9fb098775`

To get the DefaultRootPath, you would just need to add where you wanted Movies to be saved to (which would likely be something like /mnt/media/FILM

The DefaultProfileId is a minor level of complexity, however using the information we already know, it's is not too difficult to decipher a way we can get the ProfileId's from Sonarr. The url we would use on this instance would be `http://127.0.0.1:7878/radarr/api/profile?apikey=29ad92751c8a4debba7f61e9fb098775`

From what comes back out you need to find the "name" of the profile you want then underneath it (under items) you will see "id", it's this id that you want to use. In my instance the Profile I wanted was one I created called "Disc" which on my installation is ProfileID "8"


## Setting the bot

Go to the bot on Discord and perform the following commands:

    !set radarr.url http://127.0.0.1:7878/radarr
    !set radarr.apikey 29ad92751c8a4debba7f61e9fb098775
    !set radarr.defaultprofileid 8
    !set radarr.defaultrootpath /mnt/media/FILM

You should get a response that looks something like this:
![radarr-discord-setup](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/radarr/radarr-discord-setup.png)

This marks the end of setting up your bot for Radarr.


### So what now?

There are several commands that use the Radarr API, to which we will update with later...
