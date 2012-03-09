## tftpd

dnsmasq

Which interface is connected?

``ifconfig eth0 | grep RUNNING``

## Slow down loopback interface

On

``tc qdisc add dev lo root handle 1:0 netem delay 20msec``

Off

``tc qdisc del dev lo root``