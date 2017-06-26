## Remove containers

```bash
docker rm `docker ps --no-trunc -aq`
```

## Remove images

```bash
docker rmi `docker images -aq`
```

```bash
docker images | grep your_project | awk '{ print $3 }' | sort | uniq | xargs docker rmi -f
```

```bash
docker-compose rm --all
```