- https://wiki.debian.org/DebianRepository/SetupWithReprepro
- https://blog.packagecloud.io/eng/2017/03/23/create-debian-repository-reprepro/
- https://blog.packagecloud.io/eng/2015/08/04/apt-repository-internals/

## Query configuration

```
apt-config dump 
```

## Get package configuration selections

```
apt install debconf-utils
```

```
debconf-get-selections | grep percona
```