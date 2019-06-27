## XPath from command line

```
sudo apt install libxml-xpath-perl
```

```
xpath -q -e '//somenode/text()' test.xml 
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