```
rake db:drop db:create db:migrate db:seed RAILS_ENV=production
```

```
rails s -p 3001 -e production rails_serve_static_files=true
```

Version upgrade:

```
rake db:migrate assets:clobber assets:precompile RAILS_ENV=production
powder restart
```
