```
sudo pip install tox pytest pylama
```

## tox.ini

```ini
[tox]
envlist = py36

[testenv]
deps =
    pytest
    pylama
commands =
    pytest
    pylama
```