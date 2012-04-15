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

``vlc -vvv tetris.au --sout '#transcode{acodec=ulaw,ab=64,scale=1,channels=1,ar=8000}:rtp{dst=192.168.0.2,port-audio=10000}'``