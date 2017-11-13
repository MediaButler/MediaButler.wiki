## TheMovieDb API
We use TheMovieDb for the command `film` which communicates directly with the api, as the code is open sourced we should not advertise our codes. Fortunately it is not too difficult, just head over to the URL

https://www.themoviedb.org/settings/api

And you should find the key under "API Key (v3 auth)"

Open up the apiauth.json file and edit the section

    {
      "themoviedbkey": "TMDB_API_KEY_HERE"
    }

Replacing `TMDB_API_KEY_HERE` with the API given to you above.