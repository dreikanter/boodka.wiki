Dump:

```
sqlite3 production.sqlite3 .dump > backup.sql
```

Import:

```
cat backup.sql | sqlite3 production.sqlite
```

Rebuild production DB:

```
rake db:drop db:create db:migrate db:seed RAILS_ENV=production
```