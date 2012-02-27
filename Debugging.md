## GDB

### Subsitute path

`set substitute-path "/bad/path" "/good/path"`

### Backtrace

```
bt
bt full
thread apply all bt
thread apply all bt full 
```

### Background execution


``set target-async on``
    Enable asynchronous mode.

``set target-async off``
    Disable asynchronous mode.

``show target-async``
    Show the current target-async setting. 


## Emacs GDB

`M-x gdb-many-windows`

## Core dump

``ulimit -c unlimited``