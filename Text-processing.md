## Sed

* ``/^$/d`` Remove blank lines
* ``/^[ \t]*$/d`` Remove whitespaced lines
* ``n;s/$/\nczesc/`` Insert line every n lines

## AWK

* ``NR % 3 == 0 {print ""} 1`` Insert blank line every N line
* ``{printf "%s ", $0}`` Replace newlines with space