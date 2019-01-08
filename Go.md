## Install dep 

```
curl https://raw.githubusercontent.com/golang/dep/master/install.sh | sh
```

## Show dep status

```
dep status
```

## Update dependencies

```
dep ensure -update
```

## Set up go home:

```
mkdir ~/gocode
```

.bashrc:

```
export GOPATH="$HOME/gocode"
export PATH="$PATH:$HOME/gocode/bin"
```

## Install project from github:

```
go get github.com/cenkalti/backoff
```

## Install all project dependencies:

```
go get -v ./...
```
