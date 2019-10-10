

## Startup

```bash
ipython profile create
```

Edit script _~/.ipython/profile_default/ipython_config.py_ :

```python
c.InteractiveShellApp.exec_lines = '''
import pandas as pd
pd.set_option('display.height',1000)
pd.set_option('display.max_rows',500)
pd.set_option('display.max_columns',500)
pd.set_option('display.width',1000)
'''.splitlines()

```