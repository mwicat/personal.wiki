## statsd timer function

```python
from statsd import StatsClient

statsd = StatsClient()

with statsd.timer('timername'):
    timed_function()
```