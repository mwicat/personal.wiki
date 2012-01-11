Symbian
zsh+telnetd

Telnet server acts weird. It asks you for password and exists unexpectedly. Perhaps a bug or a feature (key timer?). Solution: type simple password like "adadadad" - it has to be 8 letters.

Also, put this in .telnetrc:

<your hostname>
 toggle crlf

Also, backspace is mapped to ^H
Linux
Networking

    ath9k module doesn't work well with hostapd master on the other side (ath5k in this case). It keeps disconnecting and can't reassociate.

    poor switching/routing performance between wlan0 master interface controlled by hostapd with WPA-AES and wlan1 ad-hoc WEP interface.

VirtualBox
change resolution

VBoxManage controlvm winxp setvideomodehint 1024 575 24
Vim

    set noeol to stop vim from adding newline '\n' at the end of file (emacs doesn't do this).

SSH behind SSH

ssh_config:
Host *.foo.internal
ProxyCommand ssh gateway.foo.com exec nc %h %p
