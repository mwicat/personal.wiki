## wifite

```
sudo add-apt-repository ppa:ed10vi86/wifi
sudo apt-get update
sudo apt-get install aircrack-ng
wget 'http://wifite.googlecode.com/svn/trunk/wifite.py'
chmod +x wifite.py
sudo ./wifite.py
```

## cuda

``gedit /boot/grub/grub.cfg``

``nouveau.modeset=0``

``gedit /etc/modprobe.d/blacklist.conf``

``blacklist nouveau``