## Faster rsync

```
rsync -av --progress -e "ssh -T -o Compression=no -x" srchost:/srcpath /dstpath
```

```
T: turn off pseudo-tty to decrease cpu load on destination.
o Compression=no: Turn off SSH compression.
x: turn off X forwarding if it is on by default.
```