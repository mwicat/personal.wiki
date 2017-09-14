## Eval command

```
mongo yourdb --eval 'db.serverStatus()' -u user -p password
```

## Check status

```
db.serverStatus()
```

## List collections

```
db.getCollectionNames()
```

## List records

```
db.collectionName.find()
```

## List users

```
db.getUsers()
```