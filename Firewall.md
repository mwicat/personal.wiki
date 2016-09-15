## block incoming http except ip

``iptables -A INPUT -p tcp --destination-port 80 -j DROP -s ! 1.2.3.4``

## remove rule

``iptables -D INPUT -p tcp --destination-port 80 -j DROP -s ! 1.2.3.4``