## parallel command

``cat urls.lst | parallel -j100 wget {}``

## parallel ssh

``parallel -k echo ssh -n {} hostname ::: host{1..4}``

``parallel-ssh -o results -H host1 -H host2 hostname``

``parallel --no-notice --tagstring {} -k ssh -n {} hostname ::: s{1..15}.mesos.services.ams.osa``

## parallel sniff

``parallel-ssh -h hosts -o results tcpdump -i any -s 0 -U -n -w - 'tcp port 80'``

## rsync

``cat hosts | parallel rsync -avz '{}:/var/log/apache2/other_vhosts_access.log*' {}/``