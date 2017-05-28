# Slack

* [Message Builder](https://api.slack.com/docs/messages/builder)
* [Message Buttons](https://api.slack.com/docs/message-buttons)
* [URL Verification](https://api.slack.com/events/url_verification)

## GetRiddle

###### Request

###### Response

```json
{
    "text": "What is AWS Lambda?",
    "attachments": [
        {
            "text": "",
            "fallback": "You are unable to get the answer",
            "callback_id": "wopr_game",
            "color": "#00FF00",
            "attachment_type": "default",
            "actions": [
                {
                    "name": "game",
                    "text": "Get Answer",
                    "type": "button",
                    "value": "1"
                }
            ]
        }
    ]
}
```

# AWS
* [Input Format of a Lambda Function for Proxy Integration](http://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-set-up-simple-proxy.html#api-gateway-simple-proxy-for-lambda-input-format)
