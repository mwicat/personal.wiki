# Memory

```python
from guppy import hpy
hp = hpy()
h = hp.heap()
print h
```

```python
import objgraph
objs = objgraph.by_type('myclass')
objgraph.show_backrefs(objgraph.by_type('myclass')[0])
```
