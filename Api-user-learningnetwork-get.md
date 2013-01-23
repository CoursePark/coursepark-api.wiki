# Description

This method is to retrieve a list of Learning Networks the user is in.

# Method & URL

- `GET` `https://secure.coursepark.com/api/user/:userId/learning-network`
- `GET` `https://secure.coursepark.com/api/user/:userId/learning-network?role[]=member&role[]=admin`
- `GET` `https://secure.coursepark.com/api/user/:userId/learning-network?role=admin`
- `GET` `https://secure.coursepark.com/api/user/:userId/learning-network?role=member,admin,invitee`

# Authentication

**ACCESS_USER_REQUIRED:** Method requires a logged in user.

# Arguments

**role** (_Optional_, default='member', `text`)
> Filter by the given roles. Accepts multiple roles either by array or comma-separated string. Possible types are `member`, `admin`, and `invitee`.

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
			"role": "admin"
		},
		{
			"id": 2,
			"name": "Learning Network 2",
			"description": "Learning Network Description 2",
			"role": "member"
		}		
	]
}
```

# Error Codes