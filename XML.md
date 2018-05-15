## ElementTree

```python
import xml.etree.ElementTree as ET

root = ET.fromstring(countrydata)
node = root.findall("//country/neighbor")
print(node.text)
```


## XQuery

```python
from pyquery import PyQuery as pq
d = pq(open('xml/a_team.xml').read())
notes = [(note.get('name'), note.get('duration')) for note in d("note")]
print notes
```