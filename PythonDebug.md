## PDB

```python
from pdb import set_trace; set_trace()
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
import pydevd_pycharm; pydevd_pycharm.set_trace(debug_host, port=debug_port, stdoutToServer=True, stderrToServer=True)
```

## WinPDB

port: 51000
http://winpdb.org/docs/embedded-debugging/

``sudo pip install winpdb``

### Server

``rpdb2 -s -d -r script.py``

or

``import rpdb2; rpdb2.start_embedded_debugger('haslo', fAllowRemote=True, timeout=60)``


### Client

``winpdb -olocalhost -a script.py``

