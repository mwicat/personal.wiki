## Streaming to standard output

`ffmpeg -i "$1" -f matroska -vcodec $vcodec -acodec $acodec -`


* Working
    * libtheora / libmp3lame / mkv
* Not working
    * mpeg4 / libaac / 3gp
    * mpeg4 / libmp3lame / mp4

## Streaming any video to mkv

`ffmpeg -i "$1" -f matroska -vcodec libtheora -acodec libmp3lame -`

