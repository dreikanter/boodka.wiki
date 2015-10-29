Dump:

```
sqlite3 production.sqlite3 .dump > backup.sql
```

Import:

```
cat backup.sql | sqlite3 production.sqlite
```