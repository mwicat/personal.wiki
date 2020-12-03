## Install

```
sudo pip3 install hvac
```

## Read KV

```python
import hvac


client = hvac.Client()

secret_version_response = client.secrets.kv.v2.read_secret_version(
    mount_point='kv',
    path='/my/path',
)

data_dict = secret_version_response['data']['data']
print(data_dict)
```