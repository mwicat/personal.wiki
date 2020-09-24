## Linux format database

```
sudo apt-get install -y geoip-database
```

## API format database

First you have to sign in to Maxmind service to download mmdb file

```
sudo pip3 install geoip2
```

```python
import geoip2.database
db = geoip2.database.Reader('/var/tmp/GeoLite2-Country.mmdb')
db.country('8.8.8.8')
```
