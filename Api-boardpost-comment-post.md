# Description

This method is for adding a comment to a post.

# Method & URL

`POST` `https://www.coursepark.com/api/board-post/:boardPostId/comment`

# Authentication

ACCESS_USER_REQUIRED: Method requires a logged in user.

# Arguments

**boardPostId** (_required_, `id`)
> A post ID.

**userId** (_required_, `integer`)
> The user ID.

**body** (_required_, `text`)
> A comment.

# Example Response

```json
{
	"status": {
		"code": 200,
		"message": "Ok",
		"type": "ok",
		"details": null
	},
	"data": [
		{
			"id": 1,
			"boardPostId": 2,
			"userId": 2,
			"body": "Sample comment",
			"created": "2013-12-06T01:55:00Z",
		}
	]
}
```
# Error Codes