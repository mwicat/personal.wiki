## Canonical representation (with sort keys)

```
python -c 'import json, sys; print(json.dumps(json.load(sys.stdin), sort_keys=True, indent=4))' < m1.json
```