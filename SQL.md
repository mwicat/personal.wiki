## sqlite
### Update datetime rows

``update messages set timestamp=datetime(timestamp, '-20 seconds');``
``update messages set timestamp=datetime(timestamp, '-20 seconds') where time(timestamp) > '10:37:00';``

sccpsoftkeyevent

### Select datetime rows

``select number from messages where time(timestamp) > '10:37:00';``
