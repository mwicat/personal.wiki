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