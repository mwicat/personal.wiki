## Ethernet

```
sudo apt-get install build-essential linux-headers-generic linux-headers-`uname -r`
wget -O- http://linuxwireless.org/download/compat-wireless-2.6/compat-wireless.tar.bz2 | tar -xj
cd compat-wireless-*
./scripts/driver-select alx
make
sudo make install
sudo modprobe alx
```
