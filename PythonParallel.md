## python parallel map

```python
from multiprocessing import Pool


pool_size = 100
pool = Pool(processes=pool_size)

lst = range(10)

def f(x):
    return x*2

for i, result in enumerate(pool.imap_unordered(count, lst)):
    print('%d/%d' % (i, len(lst)))
```

## parallel apply

```python
from multiprocessing import Pool


pool_size = 100
pool = Pool(processes=pool_size)

lst = range(10)

def f(x):
    return x*2

def callback(result):
    print('finished')


x = 10
pool.apply_async(f, x, {}, callback)
```