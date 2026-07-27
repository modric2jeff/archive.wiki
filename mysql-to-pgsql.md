https://wiki.postgresql.org/wiki/Converting_from_other_Databases_to_PostgreSQL
https://www.percona.com/blog/migrating-from-mysql-to-postgresql-using-pgloader/
https://docs.mattermost.com/deployment-guide/manual-postgres-migration.html

`docker pull mattermost/mattermost-pgloader:v3.6.9`

```
LOAD DATABASE
     FROM mysql://user:pass@mysql/db
     INTO postgresql://user:pass@pgsql/db

CAST
     type datetime to timestamp drop default drop not null

WITH

     data only,
     create no tables,
     create no indexes,
     no foreign keys,
     reset sequences,

     workers = 8,
     concurrency = 1,
     multiple readers per thread;
```