## parallel command

``cat urls.lst | parallel -j100 wget {}``

## parallel ssh

``parallel-ssh -o results -H host1 -H host2 hostname``

## parallel sniff

``parallel-ssh -h hosts -o results tcpdump -i any -s 0 -U -n -w - 'tcp port 80'``