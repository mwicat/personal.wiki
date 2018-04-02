```
sudo pip install mido rtmidi
```

```python
import sys

import mido
from mido import Message

if len(sys.argv) < 2:
    outputs = mido.get_output_names()
    print('Usage: SCRIPT OUTPUT (one of: %s)' % ','.join(
        "'%s'" % x for x in outputs))
    sys.exit(1)

outp = sys.argv[1]

port = mido.open_output(outp)

#msg = Message('note_on', note=60)

# https://github.com/gluon/AbletonLive9_RemoteScripts/blob/master/LPD8/config.py
cc = Message('control_change', channel=0, control=1, value=127, time=0)
port.send(cc)
```