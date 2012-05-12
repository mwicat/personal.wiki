## mp3 conversion

``ffmpeg -i file.mp4 file.mp3``

``sudo apt-get install ffmpeg libavcodec-extra-52``

## disable password locking

``gsettings set org.gnome.desktop.lockdown disable-lock-screen 'false'``

## Managing services

### Best

``rcconf``

### Worse

```
sudo update-rc-d
update-rc.d -f hdparm remove
```

```
sudo apt-get install sysv-rc-conf
sudo sysv-rc-conf
```

### Preseeding

Partman preseed:
http://d-i.alioth.debian.org/manual/example-preseed.txt
http://askubuntu.com/questions/96784/ubiqity-preseed-to-have-aligned-partitions-on-disk

```
# partition the disk
# wipe everything and put everything in /
d-i partman/filter_mounted boolean false
d-i partman/unmount_active boolean false
d-i partman-auto/choose_recipe select atomic
d-i partman-auto/disk string /dev/sdb
d-i partman-auto/method string regular
d-i partman-auto/choose_recipe select atomic
d-i partman/confirm_write_new_label boolean true
d-i partman/choose_partition select finish
d-i partman/confirm boolean true
```

http://www.mybinarylife.net/2011/07/ubuntu-1104-custom-ubiquity-installer.html

```
debconf-set-selections /preseed.conf
ubiquity --automatic -d --desktop --gtk-ui
```