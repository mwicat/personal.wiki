client: ``apt-get install nfs-common``
server: ``apt-get install nfs-kernel-server``


## /etc/exports

```
/export       10.0.0.0/8(rw,fsid=0,insecure,no_subtree_check,async,no_root_squash)
```

## Restart

```
sudo exportfs -ra
```

## Show mounts

```
showmount -e host
```

## Mount

``sudo mount 192.168.1.42:/export /mnt``

## Fstab

``192.168.1.42:/export /mnt nfs auto 0 0``
