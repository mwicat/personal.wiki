## Selected track control

http://stc.wiffbi.com/

## Mute arm solo current track

https://sonicbloom.net/en/futility-free-max-for-live-effect-to-mute-solo-arm-tracks-and-more/

## Presets folder

```
~/Music/Ableton/User Library/Presets
```

## Default record folder

```
~/Music/Ableton/Live Recordings/Temp-1 Project/Samples/Recorded
```

## Open second instance

```
open -n /Applications/Ableton\ Live\ 10\ Suite.app
```

## Make video editable

decode 1-5 minute:

```
ffmpeg -i input.mp4 -c:v mjpeg -q:v 3 -c:a copy -ss 00:01:00 -t 00:05:00 output.mov
```

## Read ALS project file

```
gzip -cd project.als > project.xml
```

## Hotkeys

- current track - http://stc.wiffbi.com/

## Options

https://help.ableton.com/hc/en-us/articles/209772865-Options-txt-file

* osx

```
vi "$HOME/Library/Preferences/Ableton/Live 9.7.1/Options.txt"
```

```
-ReWireMasterOff
-ReWireSlaveOff
```

## Log file

### osx

```
~/Library/Preferences/Ableton/Live 9.0.4/Log.txt
```

```
tail -f ~/Library/Preferences/Ableton/Live*/Log.txt
```

### windows

```
%HOMEPATH%\AppData\Roaming\Ableton\Live 9.7.1\Preferences\Log.txt
```

## Live Database

```
brew cask install db-browser-for-sqlite
```

```
~/Library/Application Support/Ableton/Live Database/Live-files-34.db
```

## Tools

- Map external parameters - Map8 https://www.ableton.com/en/packs/max-live-essentials/
- Map midi notes to parameter values - Expression control - https://www.ableton.com/en/packs/max-live-essentials/
- Remap midi to cc etc. http://www.maxforlive.com/library/device/2360/midiconverter
- Velocity to CC - http://blog.abletondrummer.com/velocity-to-midi-cc-max-for-live-device/
- Map one knob to many parameters - multimap - https://www.ableton.com/en/packs/max-live-essentials/
- Macro for external device - http://www.maxforlive.com/library/device/2560/cc-map8
- Mono to poly synth (midi note splitter) - http://www.maxforlive.com/library/device/4849/midi-note-splitter
- Device for sending signal to multiple destinations - https://www.ableton.com/en/packs/surround-panner/
- Route any track to any track - https://www.danielrdehaan.com/devices
- Step sequencer - http://www.maxforlive.com/library/device/2890/stepone
- Advanced step sequencer - http://maxforlive.com/library/device/231/advanced-step-sequencer
- Minilogue control - http://www.maxforlive.com/library/device/3683/korg-minilogue-controller