mp3 conversion

ffmpeg -i file.mp4 file.mp3

sudo apt-get install ffmpeg libavcodec-extra-52

## Managing services

### Best

``rcconf``

### Worse

``sudo update-rc-d``

```
sudo apt-get install sysv-rc-conf
sudo sysv-rc-conf
```