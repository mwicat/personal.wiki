## Available memory

``free -mk``

## Sudo

### Retain PATH variable

```
Defaults        exempt_group=admin
Defaults        env_keep=PATH
```

## Repos

ppa:foobnix-player/foobnix
ppa:jd-team/jdownloader
Packages

aptitude
thunderbird
vlc
mplayer
smplayer
gparted
vim-gtk
emacs23
emacs23-el
ipython
screen
htop
openssh-server
python-setuptools
openjdk-6-jdk
gimp
wireshark
ettercap-gtk
nmap
socat
iptraf
mc
autossh
pidgin
pv
irssi
debootstrap
schroot
curl
wireshark
build-essential
gcc
mercurial
bzr
cvs
git-core
subversion
pdftk
nautilus-open-terminal

Sun Java

sudo add-apt-repository "deb http://archive.canonical.com/ natty partner"

update-alternatives —config java
update-alternatives —config javac

Browser

python-webkit-dev

python /usr/share/doc/python-webkit/examples/browser.py "$@"

### Copy to clipboard

``xclip -sel clip < ~/.ssh/id_rsa.pub``

### Write ISO on pendrive

``sudo apt-get install unetbootin``