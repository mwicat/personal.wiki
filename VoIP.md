## Freeswitch

### Debugging

``freeswitch -nf -core -nc``

Test dialplan:
``originate loopback/1902/skinny-patterns hangup inline``

### Remote

``sudo fs_cli -r -l info``

## Asterisk

### Debugging

``asterisk -f -v -g``

