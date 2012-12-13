## Change default schema

``SET search_path to new_schema;``

## Get function source

``select proname, prosrc from pg_proc where proname='myproc';``

## Show config option

``SHOW option``

## Move data between dbs

source:
``copy (select * from tbl limit 1) to stdout;``

dest:
``copy tbl from stdin;``

## Current activity

``SELECT datname,procpid,current_query FROM pg_stat_activity;``

## No folding

``PAGER='less -S -F' psql``

http://www.thegeekstuff.com/2009/05/15-advanced-postgresql-commands-with-examples/

## Sizes

``SELECT pg_size_pretty(pg_relation_size('ranking.tsummary'));``

``pg_size_pretty(pg_total_relation_size('ranking.tsummary'));``

## Tuning up DB import

Maybe use pg_bulkload?

* http://stackoverflow.com/questions/12206600/how-to-speed-up-insertion-performance-in-postgresql/12207237#12207237
* http://www.postgresql.org/docs/current/interactive/populate.html
* http://www.depesz.com/2007/07/05/how-to-insert-data-to-database-as-fast-as-possible/

* Pass ``-1`` to psql for single transaction
* Use truncate together with copy within transaction
* Use binary format - architecture and postgresql versions must match
* Change configuration:

```
wal_level = minimal
archive_mode = off
max_wal_senders = 0

synchronous_commit=off

maintenance_work_mem = 1GB
checkpoint_segments = 1000
```

* Disable triggers: ``ALTER TABLE tblname DISABLE TRIGGER USER``
* Drop Indexes: ``DROP INDEX myidx``
* After import: ``ANALYZE``

