## parallel command

``cat urls.lst | parallel -j100 wget {}``

## parallel scp to many hosts

``parallel-scp -r -h ~/hosts/hosts.txt foo.txt /home/irb2/foo.txt``

## parallel ssh

``parallel-ssh -P -h all_hosts grep test_host '/etc/apache2/sites-enabled/*'``

``parallel -k echo ssh -n {} hostname ::: host{1..4}``

``parallel-ssh -P -h hosts.lst hostname``

``parallel-ssh -o results -H host1 -H host2 hostname``

``parallel --tagstring {} -k ssh -n {} hostname ::: host{1..4}``

``cat hosts | parallel --files --results outdir ssh -n {} 'cat /var/log/* | gzip'``

## parallel sniff
python
``parallel-ssh -h hosts -o results tcpdump -i any -s 0 -U -n -w - 'tcp port 80'``

## rsync from

``parallel rsync -avz '{}:/var/log/apache2/other_vhosts_access.log*' {}/ << hosts``

## rsync to

``cat hosts | parallel rsync -avz src {}:dest``
