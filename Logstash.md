## Drop event

```
        if !([loglevel] == "WARN" or [loglevel] == "ERROR") {
            drop {}
        }
```

## Patterns

https://github.com/elasticsearch/logstash/blob/1.3.x/patterns/grok-patterns