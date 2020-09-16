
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
y = np.exp(x)

plt.figure()
plt.plot(x, y)
```