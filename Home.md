## Creating a new app on Heroku using Amazon S3 and Cloudfront

### Create new Rails app

`rails new my-app --database=postgresql --skip-yarn --skip-active-storage --skip-action-cable --skip-coffee --skip-test --skip-javascript`

Follow [installation instructions](https://github.com/dylanfisher/forest#installation).

You may want to install [Forest Assets](https://github.com/dylanfisher/forest-assets) to bootstrap CSS and Javascript setup.

### Heroku

[Configure Heroku and provision add-ons](https://github.com/dylanfisher/forest/wiki/Heroku)

### Amazon S3 and Cloudfront

[Configure Amazon S3 and Cloudfront](https://github.com/dylanfisher/forest/wiki/Amazon-S3,-Cloudfront-&-Rails-Assets).

### Configure DNS

Once everything is pushed to Heroku and running properly, configure your DNS and update production.rb to force SSL.

### Launch Checklist

When the time comes to launch the site, don't forget [these checklist items](https://github.com/dylanfisher/forest/wiki/Website-Launch-Checklist).