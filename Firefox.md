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