## WebKit

### JavaScriptCore - JS engine for WebKit

#### javascriptcore for python
```bash
sudo apt-get install libwebkitgtk-dev
bzr branch lp:pyjavascriptcore
sudo python setup.py install
```

## Spidermonkey

nsIDOMParser can parse only application/xml types.
HTML parsing too complicated, must have window object - http://groups.google.com/group/netscape.public.mozilla.dom/browse_thread/thread/126739f8904f94d9/4988aa78b1eea2a5?lnk=st&q=parse+html+author%3Azbarsky&rnum=1#

Important

* XPCOM 
 * nsIDOMNode
 * nsIDOMSerializer
 * nsIURI
 * [Reading files](https://developer.mozilla.org/en/Code_snippets/File_I%2F%2FO#Read_with_content_type_hint)
* DOM
 * document.implementation - Returns a DOMImplementation object associated with the current document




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

### Envjs - standalone environment, browser-like (has global window object etc.)

* Strict HTML parser (XML only)
* Does not run on xulrunner-2.0, use xulrunner-1.9.2

### HTML parser - http://ejohn.org/files/htmlparser.js

Bugs

* parsing fails on http-equiv
* HTMLtoDOM crashes - (put title in document, no push title on elems, pop title from elemes)
* can't parse doctype