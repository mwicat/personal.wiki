## VirtualBox

/etc/apt/sources.list

```
deb http://download.virtualbox.org/virtualbox/debian precise contrib
```

```
wget -q http://download.virtualbox.org/virtualbox/debian/oracle_vbox.asc -O- | sudo apt-key add -
```


## VServer

``sudo apt-get install debian-archive-keyring``

``sudo vserver maszynka build -m debootstrap -n maszynka --hostname maszynka --force --context 3 --interface dummy0:10.255.255.3/32 -- -d squeeze -m "http://ftp.pl.debian.org/debian" -- --arch amd64``

## Resize VDI

``VBoxManage modifyhd "path-of-disk-file" --resize 20000``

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

### Sync dirs

```
iwatch -rc "rsync -Cuav "$dir" host:destdir; ssh testfront1 /etc/init.d/uwsgi reload" "$dir"
```
