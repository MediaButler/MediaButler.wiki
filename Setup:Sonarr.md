# Sonarr Setup

Table of contents:
1. [Introduction](#introduction)
2. [Getting the Information I need](#getting-the-information-i-need)
3. [Setting the bot](#setting-the-bot)
4. [So what now?](#so-what-now)

## Introduction

To setup Sonarr to work on certain commands (like. addtv) we must configure MediaButler with some information.
MediaButler requires the following information to act correctly:

* URL
* ApiKey
* DefaultProfileId
* DefaultRootPath

Otherwise you will end up with an error that looks something like this:
![sonarr-addtv-fail](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/sonarr/sonarr-addtv-fail.png)

## Getting the Information I need

Getting the URL from Sonarr is relatively easy, it can be built from the information provided in this screen:
![sonarr-settings-general](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/sonarr/sonarr-settings-general.png)

From this, we can take our URL to be `http://127.0.0.1:8989/sonarr` and our apikey to be `9e13a7a0169f4bf1891292c14ee756b`

To get the DefaultRootPath, you would just need to add where you wanted TV shows to be saved to (which would likely be something like /mnt/media/TV

The DefaultProfileId is a minor level of complexity, however using the information we already know, it's is not too difficult to decipher a way we can get the ProfileId's from Sonarr. The url we would use on this instance would be `http://127.0.0.1:8989/sonarr/api/profile?apikey=9e13a7a0169f4bf1891292c14ee756b`

From what comes back out you need to find the "name" of the profile you want then underneath it (under items) you will see "id", it's this id that you want to use. In my instance the Profile I wanted was "HDTV-720p" which on a default Sonarr installation is ProfileID "3"


## Setting the bot

Go to the bot on Discord and perform the following commands:

    !set sonarr.url http://127.0.0.1:8989/sonarr
    !set sonarr.apikey 9e13a7a0169f4bf1891292c14ee756b
    !set sonarr.defaultprofileid 3
    !set sonarr.defaultrootpath /mnt/media/TV

You should get a response that looks something like this:
![sonarr-discord-setup](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/sonarr/sonarr-discord-setup.png)

This marks the end of setting up your bot for Sonarr.


### So what now?

There are several commands that use the Sonarr API, to which we will update with later...
