# Slack

* [Message Builder](https://api.slack.com/docs/messages/builder)
* [Message Buttons](https://api.slack.com/docs/message-buttons)
* [URL Verification](https://api.slack.com/events/url_verification)
* [Slash Commands - Responding to a Command](https://api.slack.com/slash-commands#responding_to_a_command)

## GetRiddle

###### Request body

###### Response body

```json
{
    "response_type": "in_channel",
    "text": "What is AWS Lambda?",
    "attachments": [
        {
            "text": "...",
            "fallback": "Unable to get answer",
            "callback_id": "mycallbackid",
            "color": "#00FF00",
            "attachment_type": "default",
            "actions": [
                {
                    "name": "answer",
                    "text": "Get Answer",
                    "type": "button",
                    "value": "1"
                }
            ]
        }
    ]
}
```

## Get Answer

###### Request body

###### Response body

# AWS
* [Input Format of a Lambda Function for Proxy Integration](http://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-set-up-simple-proxy.html#api-gateway-simple-proxy-for-lambda-input-format)
