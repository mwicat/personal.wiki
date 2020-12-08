## Encrypt/decrypt file

```
gpg -c file.txt
```

```
gpg -d file.txt.gpg
```

## Clear password cache

```
gpg-connect-agent reloadagent /bye
```