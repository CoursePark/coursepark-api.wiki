# Description

This method is to retrieve a list of Learning Networks the user is in.

# Method & URL

- `GET` `https://www.coursepark.com/api/user/:userId/learning-network`
- `GET` `https://www.coursepark.com/api/user/:userId/learning-network?role[]=member&role[]=admin`
- `GET` `https://www.coursepark.com/api/user/:userId/learning-network?role=admin&thumbSize=32`
- `GET` `https://www.coursepark.com/api/user/:userId/learning-network?role=member,admin,invitee`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged-in user or a user-app login.

# Arguments

**learningNetworkId** (_Optional_, `integer`)
> The learning network id.

**role** (_Optional_, default='member', `text`)
> Filter by the given roles. Accepts multiple roles either by array or comma-separated string. Possible types are `member`, `admin`, and `invitee`.

**thumbSize** (_Optional_, default=null, `integer`)
> If you want the thumbnail paths returned, you will have to specify the desired size. Accepted sizes are `16`, `32`, `64`, `96`, `100`, `128`, `180`, `200` and `256`.

**page** (_Optional_, default=1, `integer`)
> The requested page number.

**resultsPerPage** (_Optional_, default=10, max=100, `integer`)
> The number of results per page.

**sort** (_Optional_, default=created, `string`)
> Sort the results by either `created`, `modified`, `title` or `type`.

**order** (_Optional_, default=desc, `string`)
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
			"name": "Learning Network 1",
			"description": "Learning Network Description 1",
			"role": "admin",
			"welcomeMsg": "Learning Network welcome message 1",
			"identifier": "Learning Network identifier abc1",
			"visibility": "public",
			"thumbFullPath": "https://www.coursepark.com/images/standards/trainingarea/32.png"
		},
		{
			"id": 2,
			"name": "Learning Network 2",
			"description": "Learning Network Description 2",
			"role": "member",
			"welcomeMsg": "Learning Network welcome message 2",
			"identifier": "Learning Network identifier abc2",
			"visibility": "private",
			"thumbFullPath": "https://www.coursepark.com/uploads/images/trainingarea/32/trainingareaImage.png"
		}		
	]
}
```

# Error Codes