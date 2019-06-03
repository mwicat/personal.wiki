## profiler gui

```
sudo pip install pyprof2calltree
pyprof2calltree -i view.prof -o view.kgrind
```

```
sudo apt-get install kcachegrind
kcachegrind view.kgrind
```

## statsd timer function

```python
from statsd import StatsClient

statsd = StatsClient()

with statsd.timer('timername'):
    timed_function()
```