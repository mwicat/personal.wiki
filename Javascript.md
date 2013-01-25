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

## Select box

### GET

```
$('select[name=advertiser]').val()
$('select[name=advertiser] option:selected')
$('select[name=advertiser] option:selected').map(function() { return $(this).attr('value') })
$('select[name=advertiser] option:not(:selected)').map(function() { return $(this).attr('value') })
```

### SET

```
$('select[name=advertiser] option').attr('selected','selected');
$('select[name=advertiser] option').attr('selected', '');
$('select[name=advertiser] option[value=1925]').attr('selected', '')
```