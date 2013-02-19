## Install

http://elinux.org/RPi_Easy_SD_Card_Setup

```
unzip 2013-02-09-wheezy-raspbian.zip
sudo apt-get install dcfldd
sudo dcfldd if=2013-02-09-wheezy-raspbian.img of=/dev/sdc bs=4M
sudo sync
```

## 3G

http://shkspr.mobi/blog/2012/07/3g-internet-on-raspberry-pi-success/

```
http://ftp.arnes.si/mirrors/raspbian/raspbian/pool/main/libp/libpcap/libpcap0.8_1.3.0-1_armhf.deb
wget http://mirrordirector.raspbian.org/raspbian/pool/main/p/ppp/ppp_2.4.5-5.1_armhf.deb
sudo dpkg -i libpcap0.8_1.3.0-1_armhf.deb
sudo dpkg -i ppp_2.4.5-5.1_armhf.deb

wget -o sakis3g.tar.gz 'https://docs.google.com/file/d/0Bw6OvlF_GlN9OExmNU1HUHU5VEk/edit?usp=sharing'
tar zxf sakis3g.tar.gz
chmod +x sakis3g
sudo ./sakis3g --interactive
```