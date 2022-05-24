## Script Usage

Installing the mshuff module should automatically add the mshuff script to your path, configuration for this script occurs entirely through command line arguments:

| Argument | Datatype      | Use Case                                                     |
| -------- | ------------- | ------------------------------------------------------------ |
| -u       | string        | Domain name of the target libretime instance, omit any preceding scheme or following path, a valid example would be "foo.libretime.bar" |
| -c       | string string | Username and password of a libretime account with read/write access to the API, separated by whitespace, a valid example would be "foo bar" |
| -n       | int           | The show which is scheduled next in the running order is highly likely to have already had a playlist loaded, this argument allows targeting a show further down the running order to correctly balance mshuff generating playlists and libretime loading them. |
| -q       |               | Quiet mode, if present program output is suppressed.         |
| -v       |               | Output current version         |

These are fairly limited in scope in order to make the operation of the script itself fairly simple, if you require more sophisticated control over playlist generation you'll likely need to directly modify the source code.

## Playlist Config

When run the script reads the genre field of the target show and attempts to find a matching config file in the users XDG_CONFIG_HOME/mshuff (example ~/.config/mshuff). For instance a show with the genre tag "mellow_groove" would try to pull the config "mellow_groove.json" from the config directory. Config files can contain the following fields:

| Field    | Datatype | Use Case                                                     |
| -------- | -------- | ------------------------------------------------------------ |
| name   | string    | Name of the playlist, written to shows with an r: prefix before the mshuff playlist name |
| description   | string    | Description of the playlist, written to shows with an r: prefix before the mshuff playlist name |
| bulletin | boolean  | True/False should the show lead with a bulletin              |
| content | array      | array of json objects each defining a specific category of content that should be included in the show |
| random | array | array of strings referring to other playlist files, special case that allows show content to be picked at random from a number of different playlists, other fields are ignored if this is present |

A content object can contain the following fields:

| Field    | Datatype | Use Case |
| ---- | ---- | ---- |
| weight   | number   | Weighting of this category in track selection |
| exact | boolean | True/False should the fields only return equal in the case of an exact match, false considers fields matching if either string is contained within the other e.g. "hip" would match "hip-hop" |
| fields | object | Key/value pairs defining track fields and what value they should match to be considered for inclusion |

 This is an example of a valid playlist content definition:

```json
{
    "name": "Mellow Groove",
    "description": "Merge of 'The Groove' and 'Mellow Rap' compiled by the 2021-22 music team",
    "bulletin": true,
    "content": [
        {
            "weight": 3,
            "exact": true,
            "fields": {
              "track_type": "SONG",
              "genre": "mellow_rap"
            }
        },
        {
            "weight": 3,
            "exact": true,
            "fields": {
              "track_type": "SONG",
              "genre": "the_groove"
            }
        },
        {
            "weight": 1,
            "exact": true,
            "fields": {
              "track_type": "SWEEP",
              "genre": "general"
            }
        }
    ]
} 
```

What this means in practice is "construct a show with songs whose genre field is either "mellow_rap" or "the_groove", and also include general sweepers. The weights setup here mean that on average there will be 3 mellow_rap tracks and 3 the_groove tracks to each sweeper.

Bulletins are constructed by finding the first library item with the title "Bulletin Intro", and then following that by the most recently uploaded track with type "BULLETIN". If no bulletin was uploaded within the last 24 hours, bulletin intros are automatically disabled to prevent outdated news being re-aired.
