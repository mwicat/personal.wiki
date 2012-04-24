Autostart pageant

C:\PuTTY\pageant.exe d:\main.key d:\secondary.key

SSH configuration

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

