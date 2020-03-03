## Jupyter notebook

```bash
sudo pip install notebook
```

```bash
jupyter notebook
```

## Wav amplitude

```python
from scipy.io.wavfile import read
import matplotlib.pyplot as plt

sample_rate = input_data = read("test.wav")
samplerate, data = input_data
left = data[:,0]
right = data[:,1]
plt.plot(left)
```

## Plot RMS volume

```python
from scipy.io.wavfile import read
import matplotlib.pyplot as plt

import numpy as np

def window_rms(a, window_size):
  a2 = np.power(a,2)
  window = np.ones(window_size)/float(window_size)
  return np.sqrt(np.convolve(a2, window, 'valid'))

def to_db(y):
  y = np.abs(y)
  y /= y.max()
  return 20 * np.log10(y)

input_data = read("test.wav")
samplerate, data = input_data
length_sec = data.shape[0] / samplerate
time = np.linspace(0., length_sec, data.shape[0])
left = data[:,0]
right = data[:,1]
rms = window_rms(left, 1024)
rms = to_db(rms)
plt.plot(rms)
```