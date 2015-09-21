# Graphite

## List metrics

``http http://graphite/metrics/index.json``

## Query

``curl http://graphite/render?from=-24h&until=now&format=json&target=mytarget``