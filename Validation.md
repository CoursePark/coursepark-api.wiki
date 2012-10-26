# Description

In the event you provide invalid arguments to an API, we will return an error `400` `Invalid form data provided`. Included in the response will be the exact arguments that failed validation and why they failed. This can be very useful for displaying to users if needed. Below is an example of an API call that is providing an invalid "link" in the post data.

## Example Call

`POST https://secure.coursepark.com/api/board-post`

```json
{
	"learningNetworkId": 1,
	"body": "My body content for example.",
	"link": "invalid_link_here"
}
```

## Example Response

```json
{
	"status": {
		"code": 400,
		"message": "Invalid form data provided.",
		"type": "failure",
		"details": {
			"link": {
				"msgUri": "Invalid URL"
			}
		}
	}
}
```