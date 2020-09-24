## Show geodns locations

- https://whatsmydns.net/#A/www.yourdomain.com

## Debug queries

```
sudo -s
systemctl stop systemd-resolved
sudo SYSTEMD_LOG_LEVEL=debug /lib/systemd/systemd-resolved
```

```
dig @127.0.0.1 -p 53 google.com
```