## Show geodns locations

- https://whatsmydns.net/#A/www.yourdomain.com

## Debug local dns

```
sudo -s
systemctl stop systemd-resolved
sudo SYSTEMD_LOG_LEVEL=debug /lib/systemd/systemd-resolved
```

## dnsmasq

```
sudo apt install dnsmasq
```

```
vi /etc/dnsmasq.conf
```

```
port=53
interface=eno1
listen-address=yourip
bind-interfaces
log-dhcp
log-queries
log-facility=/tmp/dnsmasq.log
```

## Debug queries

```
dig @127.0.0.1 -p 53 google.com
```