## PDB

```
import pdb; pdb.set_trace()
```

## Remote debugging (serverside)

```
pip install remote-pdb
```

```python
from remote_pdb import set_trace; set_trace(port=4444)
```

or:

```
export REMOTE_PDB_PORT=4444
```

```python
from remote_pdb import set_trace; set_trace()
```

## PyCharm

```
sudo pip install pydevd-pycharm~=191.7479.30
```

```python
from pydevd_pycharm import set_trace; settrace(debug_host, port=debug_port, stdoutToServer=True, stderrToServer=True)
```