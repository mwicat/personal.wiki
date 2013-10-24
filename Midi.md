## Jython jfugue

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

## Midi csv extract channel

```perl
    $which_channel = 9;
    
    while ($a = <>) {
    	if (!($a =~ m/\s*[\#\;]/)) { 	# Ignore comment lines
	    if ($a =~ m/\s*(\d+)\s*,\s*(\d+)\s*,\s*(\w+_c)\s*,\s*(\d+)(.*)/) {
    	    	if ($4 == $which_channel) {
		    print("$1,$2,$3,$4$5\n");
		}
	    } else {
	    	print($a);
	    }
        }
    }
```