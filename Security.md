## Allow only one remote command

.ssh/authorized_keys:

```
command="./mycmd",no-port-forwarding,no-x11-forwarding,no-agent-forwarding PUB_KEY_DATA
```

## Allow only one sudo command

```
joe ALL=(ALL) NOPASSWD: /full/path/to/command
    ^ HOST ^ TARGET USER
```
