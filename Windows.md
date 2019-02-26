## /etc/hosts

```
c:\Windows\System32\Drivers\etc\hosts
```

## USB Install

### From windows

    diskpart
    select disk 1
    clean
    create partition primary
    select partition 1
    active
    format fs=fat32
    assign
    exit
    xcopy d:\*.* /s/e/f e:\


Read more: Install Windows Vista from Bootable USB Flash Memory Drive http://www.techmixer.com/install-windows-vista-from-bootable-usb-flash-memory-drive/#ixzz1kUwuDacL

### From Linux

http://www.webupd8.org/2010/10/create-bootable-windows-7-usb-drive.html

``sudo apt-get install ntfs-3g gparted unetbootin lilo``

```
sudo fdisk /dev/sdb
sudo mkfs.ntfs -f /dev/sdb1
sudo lilo -M /dev/sdb mbr
sudo mount -o loop win7.iso /mnt/iso
sudo mount /dev/sdb1 /mnt/usb
sudo cp -r /mnt/iso/* /mnt/usb/
```

## Environment

J2ME

WTK_HOME=c:\jwtk
JAVA_HOME=c:\jdk6

For Aptana:
SSH_CMD=C:\Program Files\TortoiseSVN\bin\TortoisePlink.exe

Git:
GIT_SSH=C:\Program Files\TortoiseSVN\bin\TortoisePlink.exe

Other:
ERLANG_HOME=C:\Program Files\erl5.8.2
SVN_SSH="C:\\Program Files\\TortoiseSVN\\bin\\TortoisePlink.exe" -l mwicat

## Progs

Tail

Hoo WinTail - http://www.hootech.com/WinTail/
