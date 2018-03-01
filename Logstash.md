## GELF

```ruby
input {

    gelf {
        host    => '0.0.0.0'
        port    => 12201
        type    => "gelf"
    }

    http {
        host => "0.0.0.0"
        port => 8044
        type => "health_check"
    }


}

filter {

}
	
output {
        stdout { codec => 'rubydebug' }
}
```

## Drop event

```
        if !([loglevel] == "WARN" or [loglevel] == "ERROR") {
            drop {}
        }
```

## Patterns

https://github.com/elasticsearch/logstash/blob/1.3.x/patterns/grok-patterns