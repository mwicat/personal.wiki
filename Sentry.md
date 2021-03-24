## sentry_sdk

```
pip install sentry-sdk
```

```python
import sentry_sdk

ca_certs = '/etc/ssl/certs/ca-certificates.crt'
sentry_sdk.init(dsn=sentry_dsn, ca_certs=ca_certs)

sentry_sdk.capture_message('test error')
```

## raven

```
pip install raven
```

```python
import raven

ca_certs = '/etc/ssl/certs/ca-certificates.crt'
client = raven.Client(sentry_dsn + '?ca_certs=' + ca_certs)

client.captureMessage('test error')
```