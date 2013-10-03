# Description

This method is for getting a list of users and their roles within the given Learning Network. You can filter by role.

# Method & URL

`GET` `https://www.coursepark.com/api/learning-network/:learningnetworkId/user`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Access using User authentication or App authentication.

# Arguments

**query** (_Optional_, `text`)
> Provide a search query that will be used to filter `firstname`, `lastname` and `email`.

**role** (_Optional_, `text`)
> The user's role in the Learning Network. Can be `member`, `admin` or `invitee`.

**avatarSize** (_Optional_, `integer`)
> If you want the thumbnail paths returned, you will have to specify the desired size. Accepted sizes are `16`, `32`, `64`, `96`, `100`, `128`, `180`, `200` and `256`.

**page** (_Required_, default=1, `integer`)
> The requested page number.

**resultsPerPage** (_Required_, default=10, max=100, `integer`)
> The number of results per page.

**sort** (_Required_, default=created, `string`)
> Sort the results by either `created`, `role`, `firstname` or `lastname`.

**order** (_Required_, default=desc, `string`)
> Order the results in either `asc` or `desc` order.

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
			"role": "member",
			"firstname": "Chesley",
			"lastname": "Brown",
			"publicProfile": true,
			"hasAvatar": true,
			"avatarFullPath": "http://www.coursepark.com/uploads/images/profile/16/profileImage1.jpg"
		},
		{
			"id": 2,
			"role": "member",
			"firstname": "Jon",
			"lastname": "Restful",
			"publicProfile": true,
			"hasAvatar": true,
			"avatarFullPath": "http://www.coursepark.com/uploads/images/profile/16/profileImage2.jpg"
		}
}
```

# Error Codes