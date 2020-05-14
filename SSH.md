## Generate key

```
ssh-keygen -t rsa -b 4096 -f your_key
```

## Add host to known keys

```
ssh-keyscan -H yourhost >> ~/.ssh/known_hosts
```

## Get host key

```
ssh-keygen -lf <(ssh-keyscan localhost 2>/dev/null)
```

## Show key info

```
ssh-keygen -l -f your_key
```

## Regenerate hosts keys

```
ssh-keygen -f /etc/ssh/ssh_host_rsa_key -N '' -t rsa
ssh-keygen -f /etc/ssh/ssh_host_dsa_key -N '' -t dsa
```

## Decrypt ssh key

``openssl rsa -in id_rsa -out id_rsa_dec``

## Autostart pageant

C:\PuTTY\pageant.exe d:\main.key d:\secondary.key

## Configuration

```
Host *
     ControlPath ~/.ssh/master-%r@%h:%p
     ControlMaster auto
     User myuser
     Compression yes
     Cipher blowfish

Host myhost
     HostName myhost
     IdentityFile ~/.ssh/id_myhost
```

## List ssh keys

``ssh-add -L``

## Remove ssh keys

``ssh-add -D``

## Show RSA fingerprint

```
ssh-keygen -lf ~/.ssh/id_rsa.pub
```

## SFTP only

https://www.digitalocean.com/community/tutorials/how-to-enable-sftp-without-shell-access-on-ubuntu-16-04

```
sudo adduser sftp_user
sudo mkdir -p /var/sftp/uploads
sudo chown root:root /var/sftp
sudo chmod 755 /var/sftp
sudo chown sftp_user:sftp_user /var/sftp/uploads
```

```
sudo vi /etc/ssh/sshd_config
```

```
Match User sftp_user
ForceCommand internal-sftp
PasswordAuthentication yes
ChrootDirectory /var/sftp
PermitTunnel no
AllowAgentForwarding no
AllowTcpForwarding no
X11Forwarding no
```

```
sudo systemctl restart sshd
```

### Authorized keys

```
sudo mkdir /etc/ssh/keys
sudo vi /etc/ssh/sshd_config
```

```
AuthorizedKeysFile /etc/ssh/keys/%u/authorized_keys
```