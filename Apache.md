## Reload

``/etc/init.d/apache2/reload``

## Grep for errors

``awk '($9 !~ /200/) { print $9, $7 }'``

### Grep accessed resources

``awk '{print $7}' < access.log``

## Log to DataFrame

```python
import sys
import apache_log_parser
import pandas as pd

line_parser = apache_log_parser.make_parser("%v %h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"")
df = pd.DataFrame(line_parser(line) for line in sys.stdin)
df.index = df.time_received_datetimeobj
df.to_msgpack('storage.msg')
```