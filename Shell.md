## Screen

```
termcapinfo xterm* ti@:te@
hardstatus alwayslastline "%{-b ck}%?%-Lw%?%{bg}%n*%f %t%?(%u)%?%{wk}%?%+Lw%? %= %{r} %H %{g} %D %d/%m/%Y %0c "
startup_message off

screen -t aptitude 0 sudo aptitude
screen 1 mc
screen -t shell 2 bash
screen -t htop 3 sudo htop
screen -t root 4 sudo mc
screen -t ipython 5 ipython
screen -t shell mc
screen -t shell mc

```

tools of trade
column (bsdmainutils)

pretty-print text in fixed size columns
fold

split text into lines of N characters
split

split one file into many smaller chunks
