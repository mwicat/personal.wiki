- https://realpython.com/pipenv-guide/

## Initialize from `setup.py`

```
pipenv install '-e .'
```

## Install from requirements.txt

```
pipenv install -r requirements.txt
```

## Custom mirror

```
pipenv install '-e .' --pypi-mirror https://yourmirror/root/addr
```