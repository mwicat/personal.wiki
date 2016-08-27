## Guess file format

http://www.headbands.com/gspot/v26x/GSpot270a.zip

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
