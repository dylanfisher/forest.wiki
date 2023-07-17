# MediaConvert

- Go to [MediaConvert job templates list](https://us-east-1.console.aws.amazon.com/mediaconvert/home?region=us-east-1#/templates/list), make sure you are in N. Virginia (us-east-1) region.
- Import new job template named `forest-transcode-video` using the file located at [https://github.com/dylanfisher/forest/blob/master/config/aws/forest-transcode-video-job-settings.json](/config/aws/forest-transcode-video-job-settings.json).
- Click the "Account" link, then copy the API endpoint URL. Add this URL to your Rails credentials:
    ```yaml
    aws_media_convert_endpoint: https://abc123.mediaconvert.us-east-1.amazonaws.com
    ```

# CloudFormation

- Go to [CloudFormation Stacks](https://us-east-1.console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks?filteringText=&filteringStatus=active&viewNested=true).
- Create a stack with new resources using the template file located at [/config/aws/forest_transcoder.yaml](https://github.com/dylanfisher/forest/blob/master/config/aws/forest_transcoder.yaml). Set the stack name to `forestTranscoder`. Specify your app's S3 bucket name as the `bucketName` parameter.

# IAM User Policy

You'll need to update your IAM S3 user with additional permissions to access MediaConvert and Lambda. Use the following JSON to add these permissions to your S3 user. For the `lambda:InvokeFunction` you'll need the Lambda function resource identifier. You can use the permissions GUI to select the function, or find the resource identifier and paste it into the JSON.

```json
{
    "Effect": "Allow",
    "Action": "lambda:InvokeFunction",
    "Resource": [
        "arn:aws:lambda:us-east-1:123456789:function:TranscodeVideo",
        "arn:aws:lambda:us-east-1:123456789:function:ffprobe"
    ]
},
{
    "Effect": "Allow",
    "Action": [
        "mediaconvert:GetJob"
    ],
    "Resource": "*"
}
```

---

TK

- Add documentation on using the transcoder and Forest::Video class
- Add documentation and additional template to create Lambda, etc.