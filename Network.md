## Ports

- rdesktop 3389
- vnc 5900
- mysql 3306
- statsd udp 8125
- graphite tcp 2003

## Show ips sending to specified port

``tcpdump -iany 'udp port 8125' | perl -nle '/(\d+\.\d+\.\d+\.\d+)\.\d+ >/ && print $1'``

``tcpdump -iany 'udp port 8125' | perl -nle '/([^ ]+)\.\d+ >/ && print $1'``

## Grep traffic

```
sudo apt-get install ngrep
sudo ngrep -W single -d eth0 'my.graphite.metric' 'port 2003'
sudo ngrep -W single -d eth0 '.*' 'udp port 8125'
```

## Dump traffic

``
tcpdump -s0 -w traffic.cap 'tcp port 80'
``

## Sync directories

``watch -n1 rsync -uavz dir/ host:dir/``

## NAT Router

## wireshark in terminal

```
sudo apt-get install tshark
```

show communications on port 15672:

```
tshark -l -f 'tcp port 15672' -i lo
```

```
-l = flush
-f - filter
```


show routing keys for bindings:
 
```
tshark -l -f 'ip host myhost' -Tfields -e amqp.method.arguments.routing_key -R 'amqp.method.method == 30' | pv -l > /dev/null
```

## Network speed

box1:
```
sudo apt-get install iperf
iperf -s
```

box2:
```
sudo apt-get install iperf
iperf -c box1
```

## HTTP/HTTPS gateway

``socat tcp-l:8080,reuseaddr,fork ssl:google.com:443,verify=0``

## Send UDP to multiple destinations

[Samplicator](http://code.google.com/p/samplicator/)

``./samplicate -p 7654 192.168.0.2/{24000..25000}``

## Change bind(2) configuration

http://freecode.com/projects/force_bind

## tftpd

## DHCP

### Show DHCP leases

``cat /var/lib/misc/dnsmasq.leases``

``cat /var/lib/dhcp/dhcpd.leases``

### Log file

``/var/log/syslog``

## Which interface is connected?

``ifconfig eth0 | grep RUNNING``

## Slow down loopback interface

On

``tc qdisc add dev lo root handle 1:0 netem delay 20msec``

Off

``tc qdisc del dev lo root``

## TCP logging proxy

``socat tcp-l:4003,fork,reuseaddr system:'"tee file_$(date +%s).log | socat - tcp:localhost:4002"'``

## Inject ICMP 

``sudo icmpush -du -sp 127.0.0.1 -c port-unreach -prot udp -psrc 43227 -pdst 4444 127.0.0.1``

## Remote Wireshark

```
mkfifo capture
sudo stdbuf -o0 tcpdump -s 1500 -w- 'not port 22' > capture
```

``stdbuf -o0 ssh localhost cat capture | wireshark -k -i-``

## Test TFTP

``atftp -g -r test.txt -l /dev/stdout localhost``

## LDAP

``sudo apt-get install ldapscripts``

ldapsearch -x -LLL -D "$user" -b "$base" -w "$passw" -h "$host"($query)" samaccountname

## Scraping

``xurl http://www.emailman.com/ldap/public.html | grep linkname -m1 | xargs tsocks wget --referer=http://www.emailman.com/ldap/public.html``

/etc/tsocks.conf:
```
server = 127.0.0.1
server_type = 5
server_port = 8989
```

## NAT Setup

``sudo apt-get install dnsmasq``

``sudo ip addr add 192.168.0.1/24 dev eth0``


``echo 1 > /proc/sys/net/ipv4/ip_forward``

``echo net.ipv4.ip_forward=1 | sudo tee -a /etc/sysctl.conf``

```
extif=eth0
intif=eth1
/sbin/iptables -t nat -A POSTROUTING -o $extif -j MASQUERADE
/sbin/iptables -A FORWARD -i $extif -o $intif -m state --state RELATED,ESTABLISHED -j ACCEPT
/sbin/iptables -A FORWARD -i $intif -o $extif -j ACCEPT
```

``sudo apt-get install iptables-persistent``

## Transparent proxy 

``sudo iptables -t nat -A PREROUTING -p tcp -m tcp -i wlan0 --dport 7777 -j REDIRECT --to-port 8888``

``sudo iptables -t nat -A POSTROUTING -s 192.168.0.101 -d 0.0.0.0/0 -j SNAT --to-source 192.168.0.103``

## Transparent SSH proxy

``sudo apt-get install python-pip python-dev``
``sudo pip install mitmproxy``

connect to proxy port 8080

## SSL sniffing

[key and cert generation](http://www.dest-unreach.org/socat/doc/socat-openssl.txt)

## Block forwarding on destination port

``sudo iptables -A FORWARD -p tcp -m tcp -i wlan0 --dport 2121 -j REJECT``

## VLAN

Install

``sudo apt-get install vlan``

Add vlan 19 tagging for eth1

```
sudo modprobe 8021q
sudo vconfig add eth1 19
sudo dhclient -d eth1.19
```

Remove vlan 19 tagging for eth1

``sudo vconfig rem eth1.19``

Remove unnecessary route added by dhclient

``sudo route del -net 0.0.0.0 dev eth1.19``

## LDAP

Download DEB file from http://directory.apache.org/apacheds/2.0/download/download-linux-deb.html

sudo apt-get install ldap-utils
ldapadd -f test/test.ldif -x -h 127.0.0.1 -p 10389

sudo apt-get install python-ldaptor
python /usr/share/pyshared/ldaptor/protocols/ldap/ldapserver.py < test.ldif

test.ldif:

```
dn: dc=example,dc=com
dc: example
description: My wonderful company as much text as you want to place 
objectClass: dcObject
objectClass: organization
o: Example, Inc.

dn: ou=people, dc=example,dc=com
ou: people
description: All people in organisation
objectclass: organizationalunit

dn: cn=Robert Smith,ou=people,dc=example,dc=com
objectclass: inetOrgPerson
cn: Robert Smith
givenName: Robert
sn: Smith
telephoneNumber: 1234
ou: Sales
```

### Statsd emulation


``ncat -ulp 8125 | stdbuf tr '|' $'\n'``

GPRS

```
wget -o sakis3g.tar.gz 'https://docs.google.com/file/d/0Bw6OvlF_GlN9R01PNWtFdjFCVkU/edit?usp=sharing'
tar zxf sakis3g.tar.gz
chmod +x sakis3g
sudo ./sakis3g --interactive
```

## Drop connections to local port

```
sudo iptables -A INPUT -p tcp --destination-port 80 -j DROP
```