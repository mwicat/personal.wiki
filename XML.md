
## XPath from command line

### perl

```
sudo apt install libxml-xpath-perl
```

```
xpath -q -e '//somenode/text()' test.xml 
```

### xmlstarlet

```
sudo apt  install xmlstarlet
```

```
xmlstarlet select --text --template --copy-of 'string(//root/level1/somechild/@foo)' file.xml
```

or

```
xmlstarlet select --text --template --match '//root/level1/somechild' --value-of '@foo' file.xml
```

## ElementTree

```python
import xml.etree.ElementTree as ET

root = ET.fromstring(countrydata)
nodes = root.findall(".//country/neighbor")
for node in nodes:
    print(node.text)
    print(node.attrib['key'])
```


## XQuery

```python
from pyquery import PyQuery as pq
d = pq(open('xml/a_team.xml').read())
notes = [(note.get('name'), note.get('duration')) for note in d("note")]
print notes
```