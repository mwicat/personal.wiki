``apt-get install nfs-kernel-server``


/etc/exports

``/export       10.0.0.0/8(rw,fsid=0,insecure,no_subtree_check,async)``

Restart:

``sudo exportfs -ra``

Mount:

``sudo mount 192.168.1.42:/export /mnt``