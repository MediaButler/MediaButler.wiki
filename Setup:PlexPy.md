# PlexPy Setup

Table of contents:
1. [Introduction](#introduction)
2. [Getting the Information I need](#getting-the-information-i-need)
3. [Setting the bot](#setting-the-bot)
4. [So what now?](#so-what-now)

## Introduction

To setup PlexPy to work on certain commands (like. history, stats, nowplaying) we must configure MediaButler with some information.
MediaButler requires the following information to act correctly:

* URL
* ApiKey

Otherwise you will end up with an error that looks something like this:
![plexpy-nowplaying-fail](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/plexpy/plexpy-nowplaying-fail.png)

## Getting the Information I need

Getting the information from PlexPy is easy, it can be built from the information provided in this screen:

![plexpy-settings-web](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/plexpy/plexpy-settings-web.png)

and this screen:

![plexpy-settings-access](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/plexpy/plexpy-settings-access.png)

From these screenshots, we can take our URL to be `http://127.0.0.1:8181/plexpy` and our apikey to be `f1249c9ecba548d01aee6a32734364d7`


## Setting the bot

Go to the bot on Discord and perform the following commands:

    !set plexpy.url http://127.0.0.1:8181/plexpy
    !set plexpy.apikey f1249c9ecba548d01aee6a32734364d7

You should get a response that looks something like this:
![plexpy-discord-setup](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/plexpy/plexpy-discord-setup.png)

This marks the end of setting up your bot for PlexPy.


### So what now?

There are several commands that use the PlexPy API, to which we will update with later...
