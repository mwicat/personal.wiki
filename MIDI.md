## Start synth on port with soundfont

``fluidsynth Pro53\ Lead.sf2 -p fluidsynth``

## Octaves

* Keyrig 60 = C3
* Kontakt 60 = C3

* FL Studio 60 = C5
* Wavosaur 60 = C4

* MIDI 60 = C5

## Music21

``import music21 as m21``

### Read midi

```python
mf = m21.converter.parse('file.mid')
k = mf.analyze('key')
getdeg = k.getScaleDegreeFromPitch
notes = mf.parts[0].notes
getdeg(notes[0])
```

### Transpose

```python
def transpose(score, key=None):
    if key is None:
        key = score.parts[0].getKeySignatures()[0]
    keyPitch, keyMode = key.pitchAndMode
    basenote = m21.pitch.Pitch('c' if keyMode == 'major' else 'a')
    ival = m21.interval.Interval(keyPitch, basenote)
    key.transpose(ival, inPlace=True)
    score.parts[0].transpose(ival, inPlace=True)
    steps = int(ival.cents) / 100
    return steps
```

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

## Read device

### Get devices

```python
from pygame import midi
midi.init()
devices = list(enumerate(midi.get_device_info(i) for i in range(midi.get_count())))
output_devices = [d for pos, d in devices if d[3] == 1]
input_devices = [d for pos, d in devices if d[2] == 1]
```

### Read events

```python
midi.init()
inp = midi.Input(2)
inp.read(256)
```

### Write events

```python
from pygame import midi
midi.init()
outp = midi.Output(midi.get_default_output_id())
outp.set_instrument(0)

def play(n, tm=0.5):
 outp.note_on(n, 127)
 import time; time.sleep(tm)
 outp.note_off(n)

```

## Play audio

```
from pygame import mixer
mixer.init()
mpf = mixer.Sound('file.wav')
mpf.play()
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
sudo apt-get install libasound2-dev swig python-dev

sudo pip install -e git+https://github.com/vishnubob/python-midi#egg=midi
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
import midi.sequencer as sequencer

def play(notes):
 for event in notes:
  buf = seq.event_write(event, tick=True)
  if buf is not None and buf < 1000:
    time.sleep(.5)

pat = midi.read_midifile('/media/mwiewiorski/multimedia/muzyka_materialy/midi/OFFSPRING_THE_-_Feelings.mid')
pat.make_ticks_abs()

seq = sequencer.SequencerWrite(sequencer_resolution=pat.resolution)
seq.subscribe_port(128, 0)
seq.start_sequencer()

play(sorted(event for track in pat for event in track))
```

### Render

``sudo apt-get install fluidsynth fluid-soundfont-gm``


### Name to pitch


```python
NOTE_POS = 'C C# D D# E F F# G G# A A# B'.split()

def name_to_pitch(name):
    octave = int(name[-1])
    short_name = name[:-1]
    pos = NOTE_POS.index(short_name)
    pitch = octave * 12 + pos
    return pitch
```


### Mididings

```
sudo apt-get install libglib2.0-dev libasound2-dev libjack-jackd2-dev libboost-dev libboost-python-dev libboost-thread-dev
sudo pip install decorator
```

