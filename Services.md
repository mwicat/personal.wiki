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

chown -R proftpd /home/ftp
