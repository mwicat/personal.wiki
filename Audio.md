## Transcode files

ls *ogg | parallel ffmpeg -i {} ../wav/{.}.wav

## Guess file format

http://www.headbands.com/gspot/v26x/GSpot270a.zip

## Convert flstudio ogg-wav to ogg

``def conv(fn): d = open(fn, 'rb').read(); open(fn.replace('wav', 'ogg'), 'wb').write(d[d.find('OggS'):])``

## Disable pulseaudio

Edit /etc/pulse/client.conf:

``autospawn = no``

``pkill pulseaudio``

## Alsa recording

```
alsamixer <F4>
Capture <SPC>
```

## Sox mp3 conversion

sudo apt-get install libsox-fmt-mp3
