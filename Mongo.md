## Check status

```
mongo yourdb --eval 'db.serverStatus()' -u user -p password
```

## List collections

```
mongo yourdb --eval 'db.getCollectionNames()' -u user -p password
```

## List records

```
mongo yourdb --eval 'db.collectionName.find()' -u user -p password
```