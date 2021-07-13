## Encrypt file

```
brew install gpg
```

```
gpg -c mysecretfile.pdf
```

## Decrypt file

```
gpg -o mysecretfile.pdf -d mysecretfile.pdf.gpg
```

## Clear password cache

```
gpg-connect-agent reloadagent /bye
```