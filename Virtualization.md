## Mount VDI

``sudo apt-get install qemu-kvm``

### Mount

```
modprobe nbd
qemu-nbd -c /dev/nbd0 <vdi-file>
mount /dev/nbd0p1 /mnt
```

### Unmount 

```
umount /mnt
qemu-nbd -d /dev/nbd0
```