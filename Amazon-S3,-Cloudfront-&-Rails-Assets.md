# Amazon S3

### Create a new bucket

US East (N. Virginia) region by default

Manage public access control lists (ACLs) for this bucket should both be disabled. Paperclip images uploaded to S3 need to be public. 

Manage public bucket policies for this bucket can be set to recommended settings. 

Add a `project` tag to help with billing organization.

### Set CORS policy

```
<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
<CORSRule>
    <AllowedOrigin>*</AllowedOrigin>
    <AllowedMethod>GET</AllowedMethod>
    <MaxAgeSeconds>3000</MaxAgeSeconds>
    <AllowedHeader>*</AllowedHeader>
</CORSRule>
</CORSConfiguration>
```

### Create a new user with programmatic access

Add an inline policy that gives full S3 permissions to this user for a single bucket:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": "s3:ListAllMyBuckets",
            "Effect": "Allow",
            "Resource": "arn:aws:s3:::*"
        },
        {
            "Action": "s3:*",
            "Effect": "Allow",
            "Resource": [
                "arn:aws:s3:::my-bucket-name",
                "arn:aws:s3:::my-bucket-name/*"
            ]
        }
    ]
}
```

# CloudFront

### Create new distribution for Heroku

Origin domain name `my-new-app.herokuapp.com`

Origin ID `Heroku`

Origin Protocol Policy `Match Viewer`

Use default settings except for the following custom Whitelist Headers in the Default Cache Behavior Settings:

```
Access-Control-Allow-Headers
Access-Control-Allow-Methods
Access-Control-Allow-Origin
Access-Control-Max-Age
Origin
```

### Create an origin for the S3 bucket

Use default settings

### Create a behavior for the S3 bucket

Path Pattern: `production/*`

Whitelist Headers:

```
Access-Control-Request-Headers
Access-Control-Request-Method
Origin
```

# Rails assets

Add rack-cors gem to gemfile:

`gem 'rack-cors', require: 'rack/cors'`

```ruby
# application.rb

config.middleware.insert_before 0, Rack::Cors do
  allow do
    origins '*'
    resource '*', headers: :any, methods: [:get, :post, :options]
  end
end
```

Configure Rack to gzip static content
```ruby
# application.rb

config.middleware.insert_after ActionDispatch::Static, Rack::Deflater
```

Add the following to your Rails credentials:

```yaml
aws:
  aws_access_key_id: YOUR_KEY_HERE
  aws_secret_key_id: YOUR_SECRET_HERE
  aws_region: us-east-1
  s3_bucket_name: my-bucket-name

asset_host: https://abc123.cloudfront.net
host_origin: https://my-app.herokuapp.com
```

Configure Paperclip and public file headers:

```ruby
# production.rb

config.public_file_server.enabled = ENV['RAILS_SERVE_STATIC_FILES'].present?
config.public_file_server.headers = {
  'Cache-Control' => 'public, max-age=31536000'
}

config.action_controller.asset_host = Rails.application.credentials.dig(:asset_host)

config.paperclip_defaults = {
  storage: :s3,
  preserve_files: true,
  s3_region: Rails.application.credentials.dig(:aws, :aws_region),
  s3_credentials: {
    bucket: Rails.application.credentials.dig(:aws, :s3_bucket_name),
    access_key_id: Rails.application.credentials.dig(:aws, :aws_access_key_id),
    secret_access_key: Rails.application.credentials.dig(:aws, :aws_secret_key_id)
  },
  url: ':s3_alias_url',
  path: '/production/:class/:attachment/:id_partition/:style/:filename',
  s3_headers: { 'Cache-Control' => 'public, max-age=31536000' },
  s3_protocol: :https,
  s3_host_alias: Rails.application.credentials.dig(:asset_host).sub(/^https?:\/\//, '')
}
```