file size sum

``ls -l | awk '{ x += $5 } END { printf "%d\n", (x / 1024 / 1024 / 1024) }'``