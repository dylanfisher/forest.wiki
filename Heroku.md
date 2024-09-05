# Heroku

### Rails configuration

Configure `puma.rb` and create `Procfile` with the following:

```
web: bundle exec puma -C config/puma.rb
release: bundle exec rake db:migrate; bundle exec rails forest:cache:clear
```

For apps running Sidekiq in a background worker:

```
worker: bundle exec sidekiq -c ${RAILS_MAX_THREADS:-5} -q default -q mailers
```

### Create a new Heroku application with the following add-ons

- Postgres
- Memcached Cloud
- Redis (For apps running Sidekiq)

### Set the Heroku git remote

`heroku git:remote -a my-app`

### Set Rails master key

Require Rails `master_key` and set master key ENV variable on Heroku

```ruby
# production.rb
config.require_master_key = true
```

`heroku config:set RAILS_MASTER_KEY=123456789`

### Schedule Heroku Postgres backups

`heroku pg:backups:schedule DATABASE_URL --at '05:00 America/New_York'`

You may also want to enable database backups that are stored in S3 for long term storage. Information on how to do this can be found at [https://github.com/dylanfisher/heroku-database-backups](https://github.com/dylanfisher/heroku-database-backups).

### PaperTrail add-on for logging

**Log Filters:**

Regex: `at=info .*status=(2\d{2}|3\d{2})`
Description: `Remove 200 and 300 requests`

Regex: `app\/worker\.\d* .*INFO: (start|done)`
Description: `Remove worker job start/done notice`

String: `sql_error_code = 00000`
Description: `Ignore Postgres OK error code`

String: `sql_error_code = 28000`
Description: `Ignore spam Postgres connections`

Configure the "Usage Notifications" setting to email to the dev address, rather than client address.

Optionally create an S3 bucket for [log archives](https://help.papertrailapp.com/kb/how-it-works/automatic-s3-archive-export).

**Helpful alerts:**

Query: `ActionView::Template::Error`

Query: `[Forest][Error]`

Query: `FATAL ArgumentError`

Query: `FATAL NoMethodError`

Query: `at=error code=H10`

Query: `Sucker Punch job error`

Query: `Elasticsearch::Transport::Transport::Errors`

# Working with a Staging environment

### Create an additional Heroku git remote

`heroku git:remote --remote staging -a my-app-staging`

Set any necessary ENV variables on the staging app:

- `heroku config:set RAILS_MASTER_KEY=abcdef12345 --remote staging`
- `heroku config:set DISABLE_ASSET_HOST=true --remote staging`
- `heroku config:set MAILER_ASSET_HOST=https://my-app-staging.herokuapp.com --remote staging`
- `heroku config:set FOREST_SHRINE_KEEP_FILES=true --remote staging`

If your app uses worker dynos, toggle the worker dyno type so that background jobs work properly.

### Linking local branches to remote apps

`git push staging development:master`

### Sync staging database with production

`heroku pg:copy my-app::DATABASE_URL DATABASE_URL --app my-app-staging`

# Migrating a staging Heroku app to production Heroku app

If you find yourself in a situation where it's easier to move a staging app to replace a production app without needing to change DNS records (e.g. if you don't control them) – OR if you are migrating from a teaser app hosted on Heroku to a separate full site also hosted on Heroku – the following checklist is helpful. 

#### On new-app

`heroku pg:backups:capture && heroku pg:backups:download`

`mv latest.dump ../old_app/db/old_app.dump`

#### On old-app

Back up old app's database

`heroku pg:backups:capture && heroku pg:backups:download`

`heroku maintenance:on`

`heroku config:set RAILS_MASTER_KEY=123456789`

`heroku pg:reset DATABASE_URL`

`r forest:db:import_to_heroku`

`heroku repo:reset`

#### On new-app

`heroku git:remote -a my-old-app`

`git push --force heroku master`

`heroku maintenance:off`

### Post launch

1. clear forest cache
1. update credentials.rb with new host_origin
1. update cloudfront Heroku origin to point to old Heroku app
1. configure add-ons
1. restart heroku