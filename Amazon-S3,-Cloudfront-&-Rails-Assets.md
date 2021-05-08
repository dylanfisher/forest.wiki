# Amazon S3

### Create a new bucket

US East (N. Virginia) region by default

Permissions:

- Block public access to buckets and objects granted through new access control lists (ACLs)
  - Off
- Block public access to buckets and objects granted through any access control lists (ACLs)
  - Off
- Block public access to buckets and objects granted through new public bucket policies
  - On
- Block public and cross-account access to buckets and objects through any public bucket policies
  - On

Add a `project` tag to help with billing organization.

### Set CORS policy

Version 1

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

Version 2

```
[
    {
        "AllowedHeaders": [
            "Authorization",
            "x-amz-date",
            "x-amz-content-sha256",
            "content-type"
        ],
        "AllowedMethods": [
            "GET",
            "POST",
            "PUT"
        ],
        "AllowedOrigins": [
            "*"
        ],
        "ExposeHeaders": [
            "ETag"
        ],
        "MaxAgeSeconds": 3000
    },
    {
        "AllowedMethods": [
            "GET"
        ],
        "AllowedOrigins": [
            "*"
        ],
        "MaxAgeSeconds": 3000
    }
]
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

### Shrine Configuration

Forest will configure Shrine to use the following subdirectories of your S3 bucket to store media files:

- `media` used to store uploaded `MediaItem` attachments
- `cache` used to store temporarily cached direct S3 file uploads

Configure a Lifecyle rule on your S3 bucket to automatically clear old files in the `cache` directory (see [Clearing Cache](https://shrinerb.com/docs/storage/s3#clearing-cache) for more information). Use the following options in your Lifecyle rule:

- Lifecycle rule name: `Expire shrine cache`
- Filter type, prefix: `cache/`
- Lifecycle rule actions:
  - Check `Expire current versions of objects`
  - Expire current version of object: after `7` days from creation
  - Check "Delete expired delete markers or incomplete multipart uploads" `7` days from creation

# Image Handler

Deploy a new Serverless Image Handler using the [AWS CloudFormation Template](https://docs.aws.amazon.com/solutions/latest/serverless-image-handler/deployment.html).

- First create an S3 bucket for your media `my-project-bucket`
- CorsEnabled: Yes
- CorsOrigin: `*` for testing, otherwise specify the domain name. # TODO: can we specify multiple domains?
- SourceBuckets: `my-project-bucket `
- DeployDemoUI: No
- LogRetentionPeriod: `1` # TODO: how important is the ability to retain these logs?
- AutoWebP: `false`

After creating the image handler, set the lamdba memory to 1024 and increase the timeout to 90 seconds. Then, update the Cloudfront origin and increase the Origin Response Timeout to 60 seconds.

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

Path Pattern: `production/*` (version 1)

Path Pattern: `media/*` (version 2)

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

Version 1

```yaml
aws:
  aws_access_key_id: YOUR_KEY_HERE
  aws_secret_key_id: YOUR_SECRET_HERE
  aws_region: us-east-1
  s3_bucket_name: my-bucket-name

asset_host: https://abc123.cloudfront.net
host_origin: https://my-app.herokuapp.com
```

Version 2

```yaml
s3:
  bucket: 'my-bucket-name'
  region: 'us-east-1'
  access_key_id: 'YOUR_KEY_HERE'
  secret_access_key: 'YOUR_SECRET_HERE'
asset_host: https://abc123.cloudfront.net
host_origin: https://my-app.herokuapp.com
image_handler_host: https://def456.cloudfront.net
```

Configure Paperclip and public file headers (version 1 only)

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