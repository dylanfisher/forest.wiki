## Creating a new app on Heroku using Amazon S3 and Cloudfront

### Create new Rails app

`rails new my-app --database=postgresql --skip-yarn --skip-active-storage --skip-action-cable --skip-coffee --skip-turbolinks --skip-test`

Follow [installation instructions](https://github.com/dylanfisher/forest#installation).

You may want to install [Forest Assets](https://github.com/dylanfisher/forest-assets) to bootstrap CSS and Javascript setup.

### Heroku

Create a new Heroku application with the following addons

- Postgres
- Memcached Cloud

Set the Heroku git remote

`heroku git:remote -a my-app`

Require Rails `master_key` and set master key ENV variable on Heroku

```ruby
# production.rb
config.require_master_key = true
```

`heroku config:set RAILS_MASTER_KEY=123456789`

Schedule Heroku Postgres backups

`heroku pg:backups:schedule DATABASE_URL --at '05:00 America/New_York'`

### Amazon S3 and Cloudfront

[Configure Amazon S3 and Cloudfront](https://github.com/dylanfisher/forest/wiki/Amazon-S3,-Cloudfront-&-Rails-Assets).

### Configure DNS

Once everything is pushed to Heroku and running properly, configure your DNS and update production.rb to force SSL.