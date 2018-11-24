_This wiki is based on [Radio4U v1.1.1](https://github.com/LazoYoung/Radio4U/releases/tag/v1.1.1)_
<br><br>

## Default permission nodes
- radio4u.playlist.use
- radio4u.radio.control
- radio4u.radio.access.others

By default, these nodes are given to new players.  
**Therefore, you don't have to manually setup permissions.**
<br><br>
## Advanced permission nodes
### Playlist
- radio4u.playlist - See command help for /playlist
- radio4u.playlist.use - View or play a playlist
#### (Operator level)
- radio4u.playlist.modify - Modify a playlist

### Radio
- radio4u.radio - See command help for /radio
- radio4u.radio.open - Open a public channel (except local one)
- radio4u.radio.close - Close my channel
- radio4u.radio.pause - Pause or resume in my channel
- radio4u.radio.skip - Skip to next song in current playlist
- radio4u.radio.playlist - Set playlist in my channel
- radio4u.radio.shuffle - Shuffle playlist in my channel
- radio4u.radio.live - Switch live-mode in my channel
- radio4u.radio.access - Join my channel
- radio4u.radio.control - Control everything in my channel (_Includes all nodes above_)
- radio4u.radio.access.others - View or join other channels
#### (Operator level)
- radio4u.radio.close.others - Close other channels
- radio4u.radio.pause.others - Pause or resume in another channel
- radio4u.radio.skip.others - Skip to next song in another channel
- radio4u.radio.playlist.others - Set playlist in another channel
- radio4u.radio.shuffle.others - Shuffle playlist in another channel
- radio4u.radio.live.others - Switch live-mode in another channel
- radio4u.radio.control.others - Control everything in another channel (_Includes all nodes above_)

### Plugin
- radio4u.plugin - See command help for /radio4u
#### (Operator level)
- radio4u.plugin.reload - Reload this plugin