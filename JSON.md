## Query 

- [JQ cheatsheet](http://cht.sh/jq)

```
sudo apt install jq
```

- https://programminghistorian.org/en/lessons/json-and-jq

### List keys

```
cat document.json | jq keys
```

### For each key in document, extract mappings/doc/properties/tags

```
cat document.json | jq '.[] | .mappings.doc.properties.tags
```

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