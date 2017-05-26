## Remove containers

```bash
docker rm `docker ps --no-trunc -aq`
```

## Remove images

```bash
docker rmi `docker images -aq`
```