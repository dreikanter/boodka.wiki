New application setup:

```
heroku create boodka-demo
heroku addons:create heroku-postgresql:hobby-dev
heroku pg:credentials DATABASE
```

At this point, take Postgres connection details from `DATABASE_URL` to the staging section in `application.yml`.

```
figaro heroku:set --environment=staging --app=boodka-demo
git push heroku master
heroku run --app=boodka-demo rake db:migrate db:seed RAILS_ENV=production
```

To purge the DB:

```
heroku pg:reset DATABASE --confirm=boodka-demo
heroku run --app=boodka-demo rake db:migrate db:seed RAILS_ENV=production
heroku run --app=boodka-demo rails r scripts/generate.rb
```

Log tail:

```
heroku logs -t --app=boodka-demo
```

Rails console:

```
heroku run --app=boodka-demo rails c
```