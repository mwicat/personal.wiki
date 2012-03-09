## Flush output socket

```python
from twisted.internet import defer

def wait(seconds, result=None):
    d = defer.Deferred()
    reactor.callLater(seconds, d.callback, result)
    return d
```

### Usage:
```python
    @defer.inlineCallbacks
    def connectionMade(self):
        for line in lines:
            line = line.rstrip()
            self.sendLine(line)
            yield wait(0.00000001)
```
