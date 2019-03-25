## Generate key

```
ssh-keygen -t rsa -b 4096 -f your_key
```

## Show key info

```
ssh-keygen -l -f your_key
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