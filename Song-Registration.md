## Change note
Until v1.0-pre, Song registration is manually done with commands.  
In future version, plugin will handle this procedure by itself.

## Register songs (until v1.0-pre)
Before you start using Radio4U, you must register .nbs files to play.  
Place those music files under the following path:  
> plugins/Radio4U/songs

And then, make use of the command below to register them.  

| Command | Description |
| ------- | ----------- |
| `/song import <fileName>` | Import the given file into plugin.<br>(`<fileName>` must include **.nbs** at the end) |
| `/song autoimport` | Import every .nbs files which ain't registered. |
| `/song discard <id>` | Unregister the song from plugin.<br>(Assigned song IDs can be found in SongRegistry.yml) |