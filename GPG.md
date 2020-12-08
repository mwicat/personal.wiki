## Encrypt/decrypt file

```
gpg --symmetric file.txt
```

```
gpg -d file.txt.gpg
```

## Clear password cache

```
gpg-connect-agent reloadagent /bye
```