## Script Usage

Installing the mshuff module should automatically add the mshuff script to your path, configuration for this script occurs entirely through command line arguments:

| Argument | Datatype      | Use Case                                                     |
| -------- | ------------- | ------------------------------------------------------------ |
| -u       | string        | Domain name of the target libretime instance, omit any preceding scheme or following path, a valid example would be "foo.libretime.bar" |
| -c       | string string | Username and password of a libretime account with read/write access to the API, separated by whitespace, a valid example would be "foo bar" |
| -n       | int           | The show which is scheduled next in the running order is highly likely to have already had a playlist loaded, this argument allows targeting a show further down the running order to correctly balance mshuff generating playlists and libretime loading them. |
| -q       |               | Quiet mode, if present program output is suppressed.         |

These are fairly limited in scope in order to make the operation of the script itself fairly simple, if you require more sophisticated control over playlist generation you'll likely need to directly modify the source code.

## Playlist Config

Show content is defined through the "genre" field which should contain the following fields in valid json:

| Field    | Datatype | Use Case                                                     |
| -------- | -------- | ------------------------------------------------------------ |
| sweeps   | array    | Array of strings defining what sweeper tags should be included |
| tracks   | array    | Array of tracks defining what track tags should be included  |
| bulletin | boolean  | True/False should the show lead with a bulletin              |

 This is an example of a valid playlist content definition:

```json
{
  "tracks": {
    "mood": "daytime;evening",
    "genre": "jazz"
  },
  "sweeps": {
    "mood": "general"
  },
  "bulletin": true
}
```

What this means in practice is "Populate this show with tracks with a mood field containing daytime or evening and/or a genre field containing jazz, sweepers tagged general, and include a bulletin if possible". 

Track/Sweeper tags are defined through the fields of a library item, and multiple tags can be defined in a single field separated by semicolons. For example, a track with the mood field "daytime;morning" will be valid for inclusion in playlists with {"mood":"daytime"} or {"mood":"morning"} in the tracks field.

Bulletins are constructed by finding the first library item with the title "Bulletin Intro", and then following that by the most recently uploaded track with type "BULLETIN". If no bulletin was uploaded within the last 24 hours, bulletin intros are automatically disabled to prevent outdated news being re-aired.
