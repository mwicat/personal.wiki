```
sudo pip install mido rtmidi
```

## Send MIDI

```python
import sys

import mido
from mido import Message

if len(sys.argv) < 2:
    outputs = mido.get_output_names()
    print 'Usage: SCRIPT output_device'
    print 'Possible devices:'
    for x in outputs:
        print x
    sys.exit(1)

outp = sys.argv[1]

port = mido.open_output(outp)

#msg = Message('note_on', note=60)

# https://github.com/gluon/AbletonLive9_RemoteScripts/blob/master/LPD8/config.py
cc = Message('control_change', channel=0, control=1, value=127, time=0)
port.send(cc)
```

## Receive MIDI

```python
import sys

import mido
from mido import Message

if len(sys.argv) < 2:
    inputs = mido.get_input_names()
    print 'Usage: SCRIPT input_device'
    print 'Possible devices:'
    for x in inputs:
        print x
    sys.exit(1)

inp = sys.argv[1]

port = mido.open_input(inp)

for msg in port:
    if msg.type == 'note_on' and msg.velocity > 0:
        print msg.note
```
