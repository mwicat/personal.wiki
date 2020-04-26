## Mount image on osx

- https://github.com/osxfuse/osxfuse/releases

```
vboximg-mount --list --verbose
```


```bash
cat <<EOF | sudo tee /etc/apt/sources.list.d/virtualbox.list
deb [arch=amd64] https://download.virtualbox.org/virtualbox/debian bionic contrib
EOF
```

```bash
wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | sudo apt-key add -
wget -q https://www.virtualbox.org/download/oracle_vbox.asc -O- | sudo apt-key add -
```

```bash
sudo apt-get update
sudo apt-get install virtualbox-6.1
```

- https://download.virtualbox.org/virtualbox/6.1.4/Oracle_VM_VirtualBox_Extension_Pack-6.1.4.vbox-extpack