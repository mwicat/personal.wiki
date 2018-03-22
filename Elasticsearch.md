## Insert document

```
curl -XPUT 'localhost:9200/twitter/_doc/1?pretty' -H 'Content-Type: application/json' -d'
{
    "user" : "kimchy",
    "post_date" : "2009-11-15T14:12:12",
    "message" : "trying out Elasticsearch"
}
'
```

## Get index mapping

``http 'http://localhost:9200/logstash-*/_mapping'``

## Filter AND with count

```json
{
  "track_scores": true,
  "sort": [
    {
      "@timestamp": "desc"
    }
  ],
  "query": {
    "bool": {
      "must": [
        {
          "term": {
            "request": "value1"
          }
        },
        {
          "term": {
            "request": "value2"
          }
        },
        {
          "term": {
            "request": "value3"
          }
        }
      ]
    }
  }
}
```