## Parse logs

```
import apache_log_parser

line_parser = apache_log_parser.make_parser("%v %h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"")
rows = (line_parser(line) for line in sys.stdin)
```

## Gather logs

``cat hosts | parallel rsync -avz '{}:/var/log/apache2/other_vhosts_access.log*' logs/{}/``


## Reload

``/etc/init.d/apache2/reload``

## Grep for errors

``awk '($9 !~ /200/) { print $9, $7 }'``

### Grep accessed resources

``awk '{print $7}' < access.log``

## Log to DataFrame

```python
import apache_log_parser
import pandas as pd

line_parser = apache_log_parser.make_parser("%v %h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"")
rows = (line_parser(line) for line in sys.stdin)
df = pd.DataFrame(rows)
df.index = df.time_received_datetimeobj
df.groupby(df.date.dt.year)
df.to_msgpack('storage.msg')
```

```python
{'pid': '6113',
 'remote_host': '127.0.0.1',
 'remote_logname': '-',
 'remote_user': '',
 'request_first_line': 'GET / HTTP/1.1',
 'request_header_referer': 'https://example.com/',
 'request_header_user_agent': 'Mozilla/5.0 (X11; U; Linux x86_64; en-US; rv:1.9.2.18)',
 'request_header_user_agent__browser__family': 'Other',
 'request_header_user_agent__browser__version_string': '',
 'request_header_user_agent__is_mobile': False,
 'request_header_user_agent__os__family': 'Linux',
 'request_header_user_agent__os__version_string': '',
 'request_http_ver': '1.1',
 'request_method': 'GET',
 'request_url': '/',
 'response_bytes_clf': '3478',
 'status': '200',
 'time_received': '[16/Aug/2013:15:45:34 +0000]',
 'time_received_datetimeobj': datetime.datetime(2013, 8, 16, 15, 45, 34),
 'time_received_isoformat': '2013-08-16T15:45:34',
 'time_received_tz_datetimeobj': datetime.datetime(2013, 8, 16, 15, 45, 34, tzinfo='0000'),
 'time_received_tz_isoformat': '2013-08-16T15:45:34+00:00',
 'time_received_utc_datetimeobj': datetime.datetime(2013, 8, 16, 15, 45, 34, tzinfo='0000'),
 'time_received_utc_isoformat': '2013-08-16T15:45:34+00:00',
 'time_us': '1966093'}
```

## Parse with pyspark

```python
import apache_log_parser
from pyspark.sql import Row

fn = '/tmp/apache.log'
line_parser = apache_log_parser.make_parser("%v %h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"")

def parse(line):
    d = line_parser(line)
    r = {
        'date': d['time_received_datetimeobj'].replace(tzinfo=None),
        'browser_family': d['request_header_user_agent__browser__family'],
        'browser_version': d['request_header_user_agent__browser__version_string'],
        'mobile': d['request_header_user_agent__is_mobile'],
        'browser_os': d['request_header_user_agent__os__family']
    }
    return Row(**r)

df = sc.textFile(fn).map(parse).toDF()
print 'parsed'

df.registerTempTable("logs")

query = """
select year(date) as year, month(date) as month, count(*) as visits
from logs
group by year(date), month(date)
order by year(date), month(date)
"""

visits_by_month = sqlContext.sql(query).toPandas()
print visits_by_browser.to_string(index=False)


query = """
select browser_family, browser_version, mobile, browser_os, count(*) as visits
from logs
group by browser_family, browser_version, mobile, browser_os
order by browser_family, browser_version, mobile, browser_os
"""

visits_by_browser = sqlContext.sql(query).toPandas()
print visits_by_browser.nlargest(25, 'visits').to_string(index=False)
```