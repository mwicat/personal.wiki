## sqlite
### Update datetime rows

``update messages set timestamp=datetime(timestamp, '-20 seconds');``

### Select datetime rows

``select number from messages where time(timestamp) > '10:37:00';``