## Core media formats

[Supported formats](http://developer.android.com/guide/appendix/media-formats.html)

## Streaming to Android

* VPlayer

## Decompile APK

[dex2jar](http://dex2jar.googlecode.com/files/dex2jar-0.0.9.8.zip)

``dex2jar sampleApp.apk``

[jad](http://www.varaneckas.com/jad/jad158e.linux.static.zip)

``for f in `find . -name '*.class'`; do ~/Downloads/jad -d $(dirname $f) -s java -lnc $f; done``