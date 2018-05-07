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

https://bastibe.de/2012-11-02-real-time-signal-processing-in-python.html

## Analyze WAVE file

```
sudo pip install soundfile matplotlib numpy
```

```python
import sys

import numpy as np
import matplotlib.pyplot as plt
import soundfile as sf


plt.style.use('ggplot')

fn = sys.argv[1]

data, samplerate = sf.read(fn)

left = data[:, 0]
right = data[:, 1]

mono = np.sum(data, axis=1)


def analyze_signal(s, title, ax):
    clippings = s[np.where(abs(s) >= 1.0)]
    print 'clippings', clippings

    duration_samples = len(s)
    duration_s = len(s) / samplerate

    t = np.linspace(0, duration_s, num=duration_samples)

    ax.plot(t, s, 'xkcd:sky blue')
    ax.set(xlabel='time (s)', ylabel='amplitude', title=title)
    ax.grid()


fig = plt.figure(1)

#analyze_signal(left, 'left', plt.subplot(211))
#analyze_signal(right, 'right', plt.subplot(212))

analyze_signal(mono, 'mono', plt.subplot())

fig.savefig("test.png")
plt.show()
```

## Capture audio

```
brew install portaudio
sudo pip install pyaudio
```

```python
import numpy
import pyaudio
import sys


pyaud = pyaudio.PyAudio()


info = pyaud.get_host_api_info_by_index(0)
numdevices = info.get('deviceCount')


if len(sys.argv) != 2:
    for i in range(0, numdevices):
        dev = pyaud.get_device_info_by_host_api_device_index(0, i)
        print '%d: %s INPUTS %s OUTPUTS %s' % (
            i,
            dev.get('name'),
            dev.get('maxInputChannels'),
            dev.get('maxOutputChannels'))
    sys.exit(1)


dev_idx = int(sys.argv[1])


stream = pyaud.open(
    format=pyaudio.paInt16,
    channels=1,
    rate=44100,
    input_device_index=dev_idx,
    input=True)


while True:
    rawsamps = stream.read(1024)
    samps = numpy.fromstring(rawsamps, dtype=numpy.int16)
    print 'Read', len(samps)
```