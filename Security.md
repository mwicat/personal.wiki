## Scan page against standards

- https://observatory.mozilla.org/
- https://infosec.mozilla.org/guidelines/web_security

## Firewall

https://www.howtogeek.com/115116/how-to-configure-ubuntus-built-in-firewall/

```
sudo ufw enable
```

```
sudo ufw status
```

```
sudo ufw deny in on eth0
sudo ufw allow in on eth0 to any port 22
```

### GUI

```
sudo apt-get install gufw
```

https://www.digitalocean.com/community/tutorials/how-to-list-and-delete-iptables-firewall-rules

### block except ip

```
iptables -A INPUT -p tcp --dport 5222 -s YOUR_IP -j ACCEPT
iptables -A INPUT -p tcp --dport 5222 -j REJECT

iptables -A INPUT -p tcp --dport 443 -s YOUR_IP -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j REJECT
```

### unblock ip

```
iptables -D INPUT -p tcp --dport 5222 -s YOUR_IP -j ACCEPT
iptables -D INPUT -p tcp --dport 5222 -j REJECT

iptables -D INPUT -p tcp --dport 443 -s YOUR_IP -j ACCEPT
iptables -D INPUT -p tcp --dport 443 -j REJECT
```

## Allow only one remote command

.ssh/authorized_keys:

```
command="./mycmd",no-port-forwarding,no-x11-forwarding,no-agent-forwarding PUB_KEY_DATA
```

## Allow only one sudo command

```
joe ALL=(ALL) NOPASSWD: /full/path/to/command
    ^ HOST ^ TARGET USER
```

## Lista installed certificates

```
cat /etc/ca-certificates.conf
```

## Install certificate

```
sudo cp foo.crt /usr/local/share/ca-certificates/foo.crt
sudo update-ca-certificates
```

## Generate certificate sign request

```bash
openssl req -new -newkey rsa:4096 -nodes -out yourdomain_com.csr -keyout yourdomain_com.key -subj "/CN=yourdomain.com"
```

## Generate self-signed certificate

```
openssl req -newkey rsa:4096 -nodes -keyout key.pem -x509 -days 365 -out certificate.pem
```

## Check certificate

```
openssl s_client -showcerts -servername google.com -connect google.com:443 -CApath /etc/ssl/certs
```

test specific host:

```bash
curl --resolve yourhost.com:443:<host ip> https://yourhost.com/
```

## Show certificate details

```
openssl x509 -in Opera.crt -text
```

## Show website certificate details

```
nmap -p 443 --script ssl-cert gnupg.org
```

## Show supported ciphers

```
nmap -p 443 --script ssl-enum-ciphers --script-args tls.servername=mydomain.net domain_or_ip
```

## Test if server has SNI

```bash
openssl s_client -servername www.mnot.net -tlsextdebug -connect www.mnot.net:443 2>/dev/null | grep "server extension"
```

## Get SSL certificate

```python
import ssl
from OpenSSL import crypto

cert = ssl.get_server_certificate(('google.com', 443))
x509 = crypto.load_certificate(crypto.FILETYPE_PEM, cert)
pubKey = x509.get_pubkey()
pubKeyString = crypto.dump_publickey(crypto.FILETYPE_PEM, pubKey)

subject = x509.get_subject()
cn = subject.CN
```

## Get info about certificate request

```
openssl req -in mycsr.csr -noout -text
```

## Recover rar password

```bash
wget 'https://github.com/magnumripper/JohnTheRipper/archive/bleeding-jumbo.zip'
unzip bleeding-jumbo.zip 
cd JohnTheRipper-bleeding-jumbo/src
./configure
make -s clean && make -sj4
cd ../run/
./rar2john ~/tmp/cherry.rar > cherry.hash
./john --format=rar cherry.hash
```

## Server ssl

```bash
openssl genrsa -out server.key 1024
openssl req -new -key server.key -x509 -days 3653 -out server.crt
cat server.key server.crt > server.pem
```

```bash
sudo socat openssl-listen:443,fork,reuseaddr,cert=server.pem -
```