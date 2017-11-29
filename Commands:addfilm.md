# AddFilm Command

Table of contents
1. [Help output](https://github.com/MediaButler/MediaButler/wiki/Commands:addfilm#help-output)
2. [Permissions and Requirements](https://github.com/MediaButler/MediaButler/wiki/Commands:addfilm#permissions-and-requirements)
3. [Examples](https://github.com/MediaButler/MediaButler/wiki/Commands:addfilm#examples)


### Help output

    = addfilm = 
    
    [Adds a Movie directly to Radarr]
    
    usage :: !addtv <imdbId> [qualityProfile] [rootPath]

### Permissions and Requirements

  Minimum permission level: 3 (Administrator Role)

  Depends on: [Radarr](https://github.com/MediaButler/MediaButler/wiki/Setup:Radarr)

  Related Commands: [film](https://github.com/MediaButler/MediaButler/wiki/Commands:film)

### Examples

Input examples:

    !addfilm tt0078748
    
    !addfilm tt0078748 HDTV-1080p
    
    !addfilm tt0078748 HDTV-1080p /mnt/media/FILM

Output example:

![addfilm-example-output](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/commands/addfilm-example-output.png)