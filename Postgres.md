## Change default schema

``''SET search_path = new_schema;``

## Get function source

``select proname, prosrc from pg_proc where proname='advert_container_update';``