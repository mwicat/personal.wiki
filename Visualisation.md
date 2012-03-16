## Plotting

### Memory usage

``pmap -d `pgrep pidgin` | grep mapped | awk '{print $4}' | sed s/.$//``

### Plotutils

```
sudo apt-get install plotutils
echo -ne '1 2\n3 4\n' | graph -T X
```

### Gnuplot

``sudo cpan DKOGAN/feedGnuplot-1.13.tar.gz``