## Streaming to standard output

```bash
ffmpeg -i "$1" -f matroska -vcodec $vcodec -acodec $acodec -
```

## Status - by video / audio / container

* Working
    * libtheora / libmp3lame / mkv
* Not working
    * mpeg4 / libaac / 3gp
    * mpeg4 / libmp3lame / mp4

## Streaming any video to mkv

```bash
ffmpeg -i "$1" -f matroska -vcodec libtheora -acodec libmp3lame -
```

