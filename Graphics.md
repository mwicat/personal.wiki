## Check image size

```
identify -format "%wx%h" image.jpg
```

## Batch scale

```bash
mogrify -path small/ -auto-orient -thumbnail 300x *.jpg
```