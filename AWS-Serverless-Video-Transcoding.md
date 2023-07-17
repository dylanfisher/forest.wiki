# MediaConvert

- Go to [MediaConvert job templates list](https://us-east-1.console.aws.amazon.com/mediaconvert/home?region=us-east-1#/templates/list), make sure you are in N. Virginia (us-east-1) region.
- Import new job template named `forest-transcode-video` using the file located at [https://github.com/dylanfisher/forest/blob/master/config/aws/forest-transcode-video-job-settings.json](/config/aws/forest-transcode-video-job-settings.json).
- Click the "Account" link, then copy the API endpoint URL. Add this URL to your Rails credentials:
    ```yaml
    aws_media_convert_endpoint: https://abc123.mediaconvert.us-east-1.amazonaws.com
    ```



---

TK

- Add documentation on using the transcoder and Forest::Video class
- Add documentation and additional template to create Lambda, etc.