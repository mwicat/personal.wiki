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

```
./devdriver_4.2_linux_64_295.41.run
./cudatoolkit_4.2.9_linux_64_ubuntu10.04.run
```