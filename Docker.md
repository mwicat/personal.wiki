## Remove containers

```bash
docker rm `docker ps --no-trunc -aq`
```

## Remove images

```bash
docker rmi -f `docker images -aq`
```

```bash
docker images | grep your_project | awk '{ print $3 }' | sort | uniq | xargs docker rmi -f
```

```bash
docker-compose rm
```

## Remove volumes

```bash
docker volume ls -q | grep your_project | xargs docker volume rm
```

## Troubleshooting

Status code 137 = oom killed -> increase available memory