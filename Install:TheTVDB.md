# Quick Note
This is only required for the public-bot branch as it may not have a link to Sonarr due to public commands. Since PR #22 It now uses Sonarr.


## TheTVDb API
We use TheTVDb API directly for the `tv` command available, as this is public software, we should not be sharing our keys. So you'll need to go to their website and register for an API Key.

https://www.thetvdb.com/?tab=apiregister

![](https://github.com/MediaButler/wiki-stuff/raw/master/tvdb/tvdb-api-register.png)

Fill out the Project Name and Project URL with some information, I don't think it matters what, but don't hold me to that.

After which you will be taken to your account page and at the bottom of the page will be the API key listed next to the project name you entered above.

This will allow you to:

    {
      "thetvdbkey": "TVDB_API_KEY_HERE"
    }

Delete out `TVDB_API_KEY_HERE` and replace it with the key you have been given from TheTVDb.