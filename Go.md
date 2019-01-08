## Set up go home:

```
mkdir ~/gocode
```

.bashrc:

```
export GOPATH=~/gocode
```

## Install project from github:

```
go get github.com/cenkalti/backoff
```

## Install all project dependencies:

```
go get -v ./...
```
