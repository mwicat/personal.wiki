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

Play

``vlc -vvv tetris.wav --sout '#rtp{dst=192.168.0.2,port-audio=24590}'``

``ffmpeg -ab 64000 -acodec copy -ar 8000 -re -f mulaw -i tetris.dat -ar 8000 -ac 1 -ab 64000 -f rtp rtp://192.168.0.2:24598``

### Transcode

``vlc -vvv tetris.au --sout '#transcode{acodec=ulaw,ab=64,scale=1,channels=1,ar=8000}:rtp{dst=192.168.0.2,port-audio=10000}'``

### Port range

16384-32767
