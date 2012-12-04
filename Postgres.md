## Change default schema

``SET search_path to new_schema;``

## Get function source

``select proname, prosrc from pg_proc where proname='myproc';``

## Move data between dbs

source:
``copy (select * from tbl limit 1) to stdout;``

dest:
``copy tbl from stdin;``