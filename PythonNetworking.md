## Dump requests

```python
import logging

def debug_requests_on():
    """Switches on logging of the requests module."""

    try:
        from http.client import HTTPConnection  # py3
    except ImportError:
        from httplib import HTTPConnection  # py2

    HTTPConnection.debuglevel = 1

    logging.basicConfig()
    logging.getLogger().setLevel(logging.DEBUG)
    requests_log = logging.getLogger("requests.packages.urllib3")
    requests_log.setLevel(logging.DEBUG)
    requests_log.propagate = True

debug_requests_on()

```