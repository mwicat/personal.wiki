Get value from dict by key string

```shell
k get secret my-secret --template='{{ index .data "key-name" }}
```
