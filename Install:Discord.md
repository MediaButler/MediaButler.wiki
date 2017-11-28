## Discord API

The Discord API is obviously the key to this bot, being a Discord bot. We understand that Discord isn't the easiest to navigate, but if you follow these steps, it should be a little easier.

### Step 1
Head over to the Discord Developer website. Located at https://discordapp.com/developers/applications/me 

![](https://github.com/MediaButler/wiki-stuff/raw/master/discord/discord-dev-homepage.png)

    Click on New App

![](https://github.com/MediaButler/wiki-stuff/raw/master/discord/discord-new-app.png)

    Fill out App Name (This will be the name of your bot)
    Add Description (although it is optional)
    Add Image (also Optional, this will be the bot's Avatar, all options are changeable later)
    Save Changes.

![](https://github.com/MediaButler/wiki-stuff/raw/master/discord/discord-create-bot-user.png)

    Scroll down the page and click "Create a Bot User"
This will give the bot an actual Discord account and a way for it to interact. Yes you are sure you want to do it.

![](https://github.com/MediaButler/wiki-stuff/raw/master/discord/discord-bot-made-token.png)

    Click Reveal Token and copy what it says there into the "token" section of settings.json. This is also the token for use with creating the Docker container.

![](https://github.com/MediaButler/wiki-stuff/raw/master/discord/discord-generate-url.png)

    Click the Generate OAuth2 URL button.

![](https://github.com/MediaButler/wiki-stuff/raw/master/discord/discord-generate-url_2.png)

    Check the box for bot, click the Copy button, paste the URL in a new tab/window.

![](https://github.com/MediaButler/wiki-stuff/raw/master/discord/discord-authorize-bot.png)

    Select your Server from the drop-down, click Authorize, and prove you're not a robot. Your bot should now be in your Server and should've sent you a PM.