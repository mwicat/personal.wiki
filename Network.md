## tftpd

## dnsmasq

Show DHCP leases

``cat /var/lib/misc/dnsmasq.leases``

## Which interface is connected?

``ifconfig eth0 | grep RUNNING``

## Slow down loopback interface

On

``tc qdisc add dev lo root handle 1:0 netem delay 20msec``

Off

``tc qdisc del dev lo root``