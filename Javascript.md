Read synchronously

```javascript
function read_sync(url) {
  var req = new XMLHttpRequest();  
  var filename = url;

  req.open('GET', filename, false);   
  req.send(null);  
  if (req.status != 0) {
    throw "Cannot open " + filename;
  }
  var xmldoc = req.responseXML;
  return xmldoc;
}
```