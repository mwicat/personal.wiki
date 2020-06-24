## Show recently ran jobs

```
grep CRON /var/log/syslog
```

```
journalctl -u cron.service
```

## List jobs for all users

``cat /var/spool/cron/crontabs/*``