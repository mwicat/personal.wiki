## Install

```
wget -qO - https://www.mongodb.org/static/pgp/server-4.0.asc | sudo apt-key add -
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/4.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.0.list
sudo apt-get install -y mongodb-org
```

## Backup

```
mongodump --host mongodb.example.net --port 27017 --username user --password 'pass' --authenticationDatabase admin --out /var/backup/mongodump --db test --collection myCollection 
```

```
mongorestore --host mongodb1.example.net --port 27017 --username user --password 'pass' /var/backup/mongodump
```

## Recover admin

```
mongo -u __system -p "$(tr -d '\011-\015\040' < path-to-keyfile)" --authenticationDatabase local
db.createUser({user:"admin",pwd:"ROOT_PASSWORD",roles:["root"]});
```

## Find master

```
db.isMaster()
```

## Show logged users

```
db.runCommand({connectionStatus : 1})
```

## Interactive

```
mongo --port yourport yourdb -u user -p password
```

## List databases

```javascript
db.adminCommand( { listDatabases: 1 } )
```

## Eval command

```
mongo yourdb -u user -p password --eval 'db.serverStatus()'
```

## Check status

```javascript
db.serverStatus()
```

## Clear collection

```javascript
db.collection.remove({})
```

## List collections

```javascript
db.getCollectionNames()
```

## Show current db

```
db
```

## List records

```javascript
db.collectionName.find().pretty()
```

## List users

```javascript
db.getUsers()
```

## Add member to replica

```
mongo --shell admin
rs.add( { host: "yourhost:27017" } )

// dont elect as primary
rs.add( { host: "yourhost:27017", priority: 0, votes: 0 } )
```

## Check replica status

```
rs.status()
```

## Show replica config

```
rs.conf()
```
