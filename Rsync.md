## Faster rsync

```
rsync -av --progress -e "ssh -T -c arcfour -o Compression=no -x" srchost:/srcpath /dstpath
```