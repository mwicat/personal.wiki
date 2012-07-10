## Freeswitch

### Debugging

``freeswitch -nf -core -nc``

Test dialplan:
``originate loopback/1902/skinny-patterns hangup inline``

### Remote

``sudo fs_cli -r -l info``

## Asterisk

### Debugging

``asterisk -f -v -g``

## RTP

### Tools

http://www.cs.columbia.edu/irt/software/rtptools/

### Receive

vlc rtp://localhost:32162

### Send

Convert to wav

``sox -t ul tetris.dat tetris.wav``

### Convert anything to mulaw

``sox mp3/dwa.mp3 -r 8000 -c 1 -b 8 -t al alaw/dwa.alaw``

``sox something.wav something.raw -t ul channels 1 rate 64k``

``ffmpeg -i something.wav -ar 8000 -ac 1 -ab 64000 -f mulaw something.raw``

``ffmpeg -i ans.wav -ar 8000 -ac 1 -ab 64000 -acodec pcm_mulaw ans_raw.wav``

``gst-launch filesrc location=file.mp3 ! decodebin2 ! audioconvert ! audioresample ! mulawenc ! audio/x-mulaw,rate=8000,channels=1 ! filesink location=file.raw``

Play

``vlc -vvv tetris.wav --sout '#rtp{dst=192.168.0.2,port-audio=24590}'``

``ffmpeg -ab 64000 -acodec copy -ar 8000 -re -f mulaw -i tetris.dat -ar 8000 -ac 1 -ab 64000 -f rtp rtp://192.168.0.2:24598``

### Transcode

``vlc -vvv tetris.au --sout '#transcode{acodec=ulaw,ab=64,scale=1,channels=1,ar=8000}:rtp{dst=192.168.0.2,port-audio=10000}'``

### Transcode mp3 to alaw on air

``echo 'elo elo co tam cześć' | python ivona.py | sox -t mp3 /dev/stdin -r 8000 -c 1 -b 8 -t al /dev/stdout``

### Inject

``sudo nmap -v -p 16384-32767 -sU 192.168.0.2  | awk '/open/{print $1}' | awk -F/ '{print "192.168.0.2/"$1}' | xargs ./samplicate -p 7654``

### Port range

16384-32767

## GStreamer

### Get pipe properties

``gst-inspect rtppcmupay``

### Stream sound to phone

``gst-launch audiotestsrc ! audioconvert ! audioresample ! mulawenc ! rtppcmupay max-ptime=20000000 ! udpsink host=10.19.0.77 port=6788``

``gst-launch filesrc location=bozenka.mp3 ! mad ! audioconvert ! audioresample ! mulawenc ! rtppcmupay max-ptime=20000000 ! udpsink host=10.19.0.77 port=6788``

``gst-launch filesrc location=test.ulaw ! rtppcmupay max-ptime=20000000 pt=0 ! udpsink host=10.19.0.77 port=6788``

http://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-good-plugins/html/gst-plugins-good-plugins-plugin-rtp.html

### Stream sound to multiple phones

``gst-launch filesrc location=bozenka.ulaw ! rtppcmupay max-ptime=20000000 pt=0 ! tee name=tee ! udpsink host=10.19.0.77 port=6788 tee. ! queue ! udpsink host=10.19.0.70 port=6788``