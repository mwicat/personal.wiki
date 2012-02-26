## WebKit

### JavaScriptCore - JS engine for WebKit

#### javascriptcore for python
```bash
sudo apt-get install libwebkitgtk-dev
bzr branch lp:pyjavascriptcore
sudo python setup.py install
```

## Spidermonkey

### xpcshell - shell with XPCOM support

```bash
sudo apt-get -y build-dep firefox
sudo apt-get install xulrunner-1.9.2
cd /usr/lib/xulrunner-1.9.2.27/
./run-mozilla.sh ./xpcshell
```

### js - shell

Take bz2 from tip:
``http://hg.mozilla.org/mozilla-central/file/tip``

```bash
cd js/src
autoconf-2.13
./configure
make
```

Envjs - standalone environment, browser-like (has global window object etc.)

HTML parser - http://ejohn.org/files/htmlparser.js