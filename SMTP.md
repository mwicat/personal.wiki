## Send mail

```
echo mymessage | mail -s Subject to@gmail.com
```

```
sudo apt-get install heirloom-mailx
```

```
heirloom-mailx -r 'from@binnie.tld' -s 'Subject Line' -S 'smtp=localhost' 'to@binnie.tld'
```