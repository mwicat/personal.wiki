
```
pip install jupyterlab ipympl
```

```
jupyter notebook --generate-config
```

in notebook

```python
%matplotlib inline
import matplotlib.pyplot as plt
import numpy as np
```

```python
x = np.linspace(-1, 2, 100)

pwr = 1/3.
def f(x): return np.pow(x, pwr)

plt.figure()
plt.plot(x, y)
```