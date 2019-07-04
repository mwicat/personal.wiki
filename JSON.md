## Canonical representation (with sort keys)

```
python -c 'import json, sys; print(json.dumps(json.load(sys.stdin), sort_keys=True, indent=4))' < m1.json
```

or:

```
sudo cpan install JSON::PP
```

```
json_pp -json_opt pretty,canonical < $1
```