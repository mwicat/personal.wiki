## Plotting

### Memory usage

```bash
sudo apt-get install feedgnuplot
while true; do echo 5; sleep 1; done | feedgnuplot --lines
```

### Plotutils

```
sudo apt-get install plotutils
echo -ne '1 2\n3 4\n' | graph -T X
```

