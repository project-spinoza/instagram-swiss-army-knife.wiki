## Welcome to the instagram-swiss-army-knife wiki!

### Following commands are available to be used.

Use help commands to see usage of command and options

to display the help index.  
`isak -help`

to display help for specific commands.  
`isak --help <command>`

Get basic information about a user.  
`isak getUserInfo -uid 53390935 -of JSON -o /output/path`  
Optional output formats available (json, console, cj(console an json))

Get the most recent media published by a user.  
`isak getRecentMediaFeed -uid 53390935 -of JSON -o /output/path`

Search for a user by name.  
`isak searchUser -q bmw -of JSON -o /output/path`  
Optional output formats available (json, console, cj(console an json)) 

Get the list of users this user follows.  
`isak getUserFollowList -uid 53390935 -of JSON -o /output/path`

Get the list of users this user is followed by.  
`isak getUserFollowedByList -uid 53390935 -of JSON -o /output/path`

Get information about a media object.  
`isak getMediaInfo -mid 1116636004468547023_43109246 -of JSON -o /output/path`  
Optional output formats available (json, console, cj(console an json))

Search for media in a given area.  
`isak searchMediaByLatLng -lat 36.131516 -lng -115.151507 -of JSON -o /output/path`

Get a list of what media is most popular at the moment.  
`isak getPopularMedia -of JSON -o /output/path`

Get a list of recent comments on a media object.  
`isak getMediaComments -mid 1116636004468547023_43109246 -of JSON -o /output/path`

Get a list of users who have liked this media.  
`isak getUserLikes -mid 1116636004468547023_43109246 -of JSON -o /output/path`

Get information about a tag object.  
`isak getTagInfo -tag bmw -of JSON -o /output/path`  
Optional output formats available (json, console, cj(console an json))

Get a list of recently tagged media.  
`isak getRecentMediaTags -tag bmw -of JSON -o /output/path`

Search for tags by name - results are ordered first as an exact match, then by popularity.  
`isak searchTags -tag bmw -of JSON -o /output/path`

Get information about a location.  
`isak getLocationInfo -locationId 1 -of JSON -o /output/path`  
Optional output formats available (json, console, cj(console an json))

Get a list of recent media objects from a given location.  
`isak getRecentMediaByLocation -locationId 1 -of JSON -o /output/path`

Search for a location by geographic coordinate.  
`isak searchLocation -lat 36.131516 -lng -115.151507 -of JSON -o /output/path`  
Optional output formats available (json, console, cj(console an json))