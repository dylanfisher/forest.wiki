# Heroku

### Rails configuration

Configure `puma.rb` and create `Procfile` with the following:

```
web: bundle exec puma -C config/puma.rb
release: bundle exec rake db:migrate
```

### Create a new Heroku application with the following add-ons

- Postgres
- Memcached Cloud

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

Log Filters:

Regex: `at=info .*status=(2\d{2}|3\d{2})?`
Description: `Remove 200 and 300 requests`

Create an S3 bucket for [log archives](https://help.papertrailapp.com/kb/how-it-works/automatic-s3-archive-export).

## Working with a Staging environment

### Create an additional Heroku git remote

`heroku git:remote --remote staging -a my-app-staging`

### Linking local branches to remote apps

`git push staging development:master`