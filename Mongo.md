## Interactive

```
mongo -p yourport yourdb -u user -p password
```

## Eval command

```
mongo yourdb -u user -p password --eval 'db.serverStatus()'
```

## Check status

```
db.serverStatus()
```

## Clear collection

```
db.collection.remove({})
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