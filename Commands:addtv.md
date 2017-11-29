# AddTV Command

Table of contents
1. [Help output](#help-output)
2. [Permissions and Requirements](#permissions-and-requirements)
3. [Examples](#examples)


### Help output

    = addtv = 
    
    [Adds a TV Show directly to Sonarr]
    
    usage :: !addtv <tvdbId> [qualityProfile] [rootPath]


### Permissions and Requirements

  Minimum permission level: 3 (Administrator Role)

  Depends on: [Sonarr](https://github.com/MediaButler/MediaButler/wiki/Setup:Sonarr)

  Related Commands: [tv](https://github.com/MediaButler/MediaButler/wiki/Commands:tv)


### Examples

Input examples:

    !addtv 71663
    
    !addtv 71663 HDTV-720p
    
    !addtv 71663 HDTV-720p /mnt/media/TV


Output example:

![addtv-example-output](https://raw.githubusercontent.com/MediaButler/wiki-stuff/master/commands/addtv-example-output.png)