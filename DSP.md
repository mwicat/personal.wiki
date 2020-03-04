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

%matplotlib inline

def to_db(y):
  y = np.abs(y)
  return 20 * np.log10(y)

def load(input_data):
    samplerate, data = input_data
    left = data[:,0]
    right = data[:,1]

    length_sec = data.shape[0] / samplerate
    time = np.linspace(0., length_sec, data.shape[0])
    rms = window_rms(left, 1024)
    rms = to_db(rms)
    return rms

inp = load(read('doctor.wav'))
outp = load(read('clip_12.wav'))

plt.rcParams['figure.figsize'] = [10, 5]
plt.plot(inp, label='in')
plt.plot(outp, label='out')
plt.legend()
plt.grid()
plt.show()
```