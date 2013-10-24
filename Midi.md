Jython jfugue

```python
#!/usr/bin/env jython

import sys
from java.io import File
from org.jfugue import *

p = Player()
fn = sys.argv[1]

print 'play'
pat = p.loadMidi(File(fn))
print pat.getMusicString()
p.play(pat)
```