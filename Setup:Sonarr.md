## Sonarr API

We aren't going to get into the whole "how to install Sonarr" here, they do a very good job over on their wiki. The easiest place to get the information you want is on the page located at

    Settings > General

![](https://github.com/MediaButler/wiki-stuff/raw/master/sonarr/sonarr-settings-general.png)

Based on the information in this picture this would fill out the following pieces of the `apiauth.json` file. This one has been filled out with the info from the 

    {
      "sonarr_baseUrl": "/sonarr",
      "sonarr_host:": "127.0.0.1:8989",
      "sonarr_apiKey": "9e13a7a0169f4bf1891292c14ee756b",
      "sonarr_defaultRootPath": "/mnt/media/TV",
      "sonarr_defaultProfileId": "3"
    }

So defaultRootPath and defaultProfileId was not set there, these are a little more complicated.
If you use the default quality profiles then you should be able to just look at the list and left > right, top > bottom. go 1, 2, 3 until you hit the ID you want, however, if you have deleted profiles this will be different and I wont be certain how to explain this on a wiki page ;-)
For defaultRootPath, it is basically where you want the files to be by default when it adds something. Which for 9 out of 10 people, is just going to be the same as you usually use.