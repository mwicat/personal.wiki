``apt-get install nfs-kernel-server``


/etc/exports
``/export       192.168.1.0/24(rw,fsid=0,insecure,no_subtree_check,async)``

``sudo exportfs -ra``