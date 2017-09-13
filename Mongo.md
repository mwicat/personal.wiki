## Check status

```
mongo yourdb --eval 'db.serverStatus()' -u user -p password
```

## List collections

```
mongo yourdb --eval 'db.getCollectionNames()' -u user -p password
```

