## block incoming http except ip

```
iptables -A INPUT ! -s myip -p tcp --destination-port 80 -j DROP
```

## remove rule

```
iptables -D INPUT ! -s myip -p tcp --destination-port 80 -j DROP
```

## firewall status

```
sudo ufw status verbose
```