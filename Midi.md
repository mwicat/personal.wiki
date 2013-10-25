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

## Editing

```
sudo apt-get install libasound2-dev
sudo pip install -e git+https://github.com/vishnubob/python-midi#egg=mid
```

```python
import midi
pat = midi.read_midifile('/media/mwiewiorski/multimedia/muzyka_materialy/midi/OFFSPRING_THE_-_Feelings.mid')
notes = sorted(event for track in pat for event in track if type(event) in [midi.NoteOnEvent, midi.NoteOffEvent])
```

### Play

```python
import time
import midi
pat = midi.read_midifile('/media/mwiewiorski/multimedia/muzyka_materialy/midi/OFFSPRING_THE_-_Feelings.mid')
pat.make_ticks_abs()
notes = sorted(event for track in pat for event in track)

import midi.sequencer as sequencer
seq = sequencer.SequencerWrite(sequencer_resolution=pat.resolution)
seq.subscribe_port(128, 0)
seq.start_sequencer()

for event in notes:
 if seq.event_write(event, False, False, True) < 1000:
   time.sleep(.5)

```