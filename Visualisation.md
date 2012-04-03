## Plotting

### Memory usage

``pmap -d `pgrep pidgin` | grep mapped | awk '{print $4}' | sed s/.$//``

``while true; do memmon pidgin; sleep 1; done | feedGnuplot --stream 0.1 --lines``

### Plotutils

```
sudo apt-get install plotutils
echo -ne '1 2\n3 4\n' | graph -T X
```

### Gnuplot

``sudo cpan DKOGAN/feedGnuplot-1.13.tar.gz``

### Flowcharts

http://search.cpan.org/~jimt/Text-Flowchart-1.00/Flowchart.pm
http://www.texample.net/tikz/