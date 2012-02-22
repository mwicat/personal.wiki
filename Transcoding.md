## Easy transcoding

sudo apt-get install h264enc

## Transcoding in Ubuntu

`sudo apt-get install ffmpeg libavcodec-extra-52 libavdevice-extra-52 libavformat-extra-52`

## Streaming to standard output

```bash
ffmpeg -i "$1" -f matroska -vcodec $vcodec -acodec $acodec -
```

### Status - video / audio / container

* Working
    * libtheora / libmp3lame / mkv
* Not working
    * mpeg4 / libaac / 3gp
    * mpeg4 / libmp3lame / mp4

## Streaming any video to mkv

```bash
ffmpeg -i "$1" -f matroska -vcodec libtheora -acodec libmp3lame -
```

## Download rtmp

sudo apt-get install librtmp0
git clone git://git.ffmpeg.org/rtmpdump 

