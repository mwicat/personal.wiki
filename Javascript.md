Read synchronously

```javascript
function read_sync(url) {
  var req = new XMLHttpRequest();  
  var filename = url;

  req.open('GET', filename, false);   
  req.send(null);  
  if (req.status != 0) {
    UnPlug2.log("Cannot open " + filename);
    throw "Cannot open " + filename;
  }
  var xmldoc = req.responseXML;
  return xmldoc;
}
```