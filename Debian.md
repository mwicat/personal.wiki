## Cross compiling for 64-bit

libc6-amd64 - Standard library for 64-bit

lib64stdc++6
lib64gcc1

These are for compilers

gcc-multilib
g++-multilib

Further libraries

-m64 - compiler option
—host=x86_64-pc-linux-gnu - configure option
-L /usr/lib64 - here are libraries for 64-bit

## Extract DEB

``ar vx filename.deb``

## List of installed packages

``grep -w install /var/log/dpkg.log | awk '{print $4}' > packages.lst``
