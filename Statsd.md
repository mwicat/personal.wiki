## Go statsd

- https://github.com/atlassian/gostatsd
- https://github.com/atlassian/gostatsd#configuring-the-server-mode


## Debug sending 

- https://github.com/atlassian/gostatsd#sending-metrics

```
echo 'my.counter:10|c' | nc -w1 -u localhost 8125
```

The format of each metric is:

- <bucket name>:<value>|<type>\n
- <bucket name> is a string like abc.def.g, just like a graphite bucket name
- <value> is a string representation of a floating point number
- <type> is one of c, g, or ms for "counter", "gauge", and "timer" respectively.

## Log received metrics

```
log-raw-metric = true
```
