## Mute arm solo current track

```
https://sonicbloom.net/en/futility-free-max-for-live-effect-to-mute-solo-arm-tracks-and-more/
```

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

## Remote scripts

### osx

```
/Applications/Ableton Live 10 Suite.app/Contents/App-Resources/MIDI Remote Scripts
```

### windows

```
C:\ProgramData\Ableton\Live 9 Suite\Resources\MIDI Remote Scripts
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

* osx
```
~/Library/Preferences/Ableton/Live 9.0.4/Log.txt
```

```
tail -f ~/Library/Preferences/Ableton/Live*/Log.txt
```

## live api docs

http://julienbayle.net/PythonLiveAPI_documentation/Live9.1.4.xml

### windows

```
%HOMEPATH%\AppData\Roaming\Ableton\Live 9.7.1\Preferences\Log.txt
```

## Python version

* 2.0.6 - 2.5.6
* /System/Library/Frameworks/Python.framework/Versions/2.5/lib/python2.5

## Live API

[Live API version 9.7.0](https://nsuspray.github.io/Live_API_Doc/9.7.0.xml)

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
- Map one knob to many parameters - multimap

## BCRXL

- live port: 6669
- preditor port: 6668
- data path: `$HOME/Documents/Isotonik/PrEditor`

## Develop remote script

```
ln -s `pwd` "/Applications/Ableton Live 10 Suite.app/Contents/App-Resources/MIDI Remote Scripts"
```