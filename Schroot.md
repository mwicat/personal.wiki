```bash
sudo debootstrap --arch i386 sid sid/ http://ftp.uk.debian.org/debian/
sudo apt-get install schroot
sudo mkdir /var/chroot
sudo editor /etc/schroot/schroot.conf
```