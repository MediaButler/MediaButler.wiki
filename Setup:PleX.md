# PleX Setup

Table of contents:
1. [Introduction](#introduction)
2. [Getting the Information I need](#getting-the-information-i-need)
3. [Setting the bot](#setting-the-bot)
4. [So what now?](#so-what-now)

## Introduction

Due to the way PleX handles authentication, rather than asking you for your PleX username and password, and potentially storing that password in plaintext. We decided to take a different path and use PleX PIN Authentication. Due to this, setting up of PleX within MediaButler is a little bit different.

## Getting the Information I need

Due to the way PleX PIN authentication works, you do not need to actually have any information at hand in order to set this up. This means we can skip right to the next section.


## Setting the bot

Go to the bot on Discord and perform the following commands:

    !kill

You should get a response that looks something like this:
![plex-setup-start](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/plex/plex-setup-start.png)


Click on the URL and insert the PIN provided to authenticate your PleX account:

![plex-account-link](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/plex/plex-account-link.png)

You will know it has sucessfully linked if you get a result that looks like this:

![plex-account-linked](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/plex/plex-account-linked.png)


After you have performed this action, please return to the bot and run:

    !kill

You should get a result that tells you we have successfully received the token and saved it. Your PleX setup is now complete.


### So what now?

Well... the kill command is probably the best first example to do. Give it a whirl after.....

![plex-setup-endtest](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/plex/plex-setup-endtest.png)

![plex-kill-sucess](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/plex/plex-kill-sucess.PNG)