``http://download.xmarks.com/download/binary/firefox``

[readitlater](https://addons.mozilla.org/firefox/downloads/latest/7661/addon-7661-latest.xpi?src=collection&collection_id=9c098dfd-d353-0183-46c0-f124fc245e12)
[gTranslate](https://addons.mozilla.org/firefox/downloads/latest/918/addon-918-latest.xpi?src=cb-dl-users)


List extensions

about:support
Addons

SQLite Manager
Live HTTP headers
Firebug
Split Browser
Adblock Plus
DOM Inspector
DownloadHelper
FoxyProxy Standard
User Agent Switcher
CookieSwap
Session Manager
Firecookie
Tamper Data
RESTClient


## Read file

```javascript
function read_file(_io_service, url) {
  var scriptableStream=Components.classes["@mozilla.org/scriptableinputstream;1"].getService(Components.interfaces.nsIScriptableInputStream);
  var channel=_io_service.newChannel(url,null,null);
  var input=channel.open();
  scriptableStream.init(input);
  var str=scriptableStream.read(input.available());
  scriptableStream.close();
  input.close();
  return str;
}
```

IRC: extdev@irc.mozilla.org

## IDL

``/usr/lib/xulrunner-devel-2.0/sdk/bin/xpidl -m typelib -I /usr/share/idl/xulrunner-2.0 nsIHttpServer.idl``