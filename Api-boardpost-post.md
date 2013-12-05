# Description

This method is for adding a post to a learning network board.

# Method & URL

`POST` `https://www.coursepark.com/api/board-post`

# Authentication

ACCESS_LOGIN_REQUIRED: Method requires a logged in user.

# Arguments

**body** (_required_, `text`)
> A post body.

**learningNetworkId** (_required_, `integer`)
> The learning network id.

**sticky** (_optional_, `boolean`, default=false)
> To set a post as a resource.

**link** (_optional_, `text`)
> The link associating with the post.

**tags** (_optional_, `text`)
> An array of tags.

**fileAttachment** (_optional_, `text`)
> The file attachment.

**validateOnly** (_optional_, `boolean`, default=false)
> To verify the transaction without actually posting the post to the board.

# Example Response

```json
{
	"status": {
		"code": 200,
		"message": "Ok",
		"type": "ok",
		"details": null
	},
	"data": {
			"id": 1,
			"userId": 10003,
			"learningNetworkId": 10001,
			"body": "Sample post",
			"created": "2011-08-08T11:00:00Z",
			"priority": 1,
			"sticky": true,
			"embed": {
				"id": 1,
				"type": "link",
				"description": "It's the most exciting release by Microsoft in years.",
				"providerName": "Techi",
				"providerUrl": "http://www.techi.com/",
				"thumbnailUrl": "http://cdn.techi.com/wp-content/uploads/2011/09/Windows-8-at-BUILD.jpg",
				"thumbnailWidth": 1089,
				"thumbnailHeight": 678,
				"width": 0,
				"height": 0,
				"url": "http://www.techi.com/2011/09/windows-8-at-build/"
			},
			"file": {}
		}
	]
}
```
# Error Codes