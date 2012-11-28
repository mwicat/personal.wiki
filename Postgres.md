## Change default schema

``SET search_path = new_schema;``

## Get function source

``select proname, prosrc from pg_proc where proname='myproc';``

## Move data between dbs

``copy (select * from adnetsys.tevent_type limit 1) to stdout;``