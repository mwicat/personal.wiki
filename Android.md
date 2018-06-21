## Core media formats

[Supported formats](http://developer.android.com/guide/appendix/media-formats.html)

## Streaming to Android

* VPlayer

## Get APK info

```bash
sudo apt-get install aapt
aapt dump badging path/to/apk
```

## Decompile APK

[dex2jar](http://dex2jar.googlecode.com/files/dex2jar-0.0.9.8.zip)

``dex2jar sampleApp.apk``

[jad](http://www.varaneckas.com/jad/jad158e.linux.static.zip)

``for f in `find . -name '*.class'`; do ~/Downloads/jad -d $(dirname $f) -s java -lnc $f; done``

## SSH

Root required

install SSHDroid
user: root
password: admin

## Sniffing

ssh into phone

```
route del default
route add default gw 192.168.0.103
```

on PC

```
sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl -w net.ipv4.conf.all.send_redirects=0
sudo sysctl -w net.ipv4.conf.wlan0.send_redirects=0
```

Wireshark filter:

``ip host 192.168.0.101 and not port 2222``