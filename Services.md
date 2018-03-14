## Ports

- rdesktop 3389
- vnc 5900
- mysql 3306
- statsd udp 8125
- graphite tcp 2003

## Directories

- jenkins /var/lib/jenkins
- mysql /var/lib/mysql/

## ProFTPd

### Setup

    mkdir /etc/proftpd
    cd /etc/proftpd
    ftpasswd --passwd --name=rsypen --home=/home/ftp/rsypen
    --shell=/bin/false --uid=1003
    ftpasswd --group --name=metryki --gid=50 --member=rsypen
    mkdir -p /home/ftp/rsypen
    chown -R proftpd /home/ftp/rsypen

### /etc/proftpd.conf

    RequireValidShell  off
    AuthUserFile  /etc/proftpd/ftpd.passwd
    AuthGroupFile /etc/proftpd/ftpd.group
