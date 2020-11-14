## Check SSD health

### install

```
apt-get install smartmontools
```

#### show drive / test info:

```
smartctl -a /dev/sda
```

### do short test

```
smartctl -t short -a /dev/sda
smartctl -a /dev/sda
```

### do long test

```
smartctl -t long -a /dev/sda
smartctl -a /dev/sda
```
