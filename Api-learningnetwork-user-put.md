# Description

This method is for joining a Learning Network and changing a user's role within a Learning Network.

# Method & URL

`PUT` `https://www.coursepark.com/api/learning-network/:learningnetworkId/user/:userId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Access using User authentication or App authentication.

# Arguments

**learningNetworkId** (_Required_, `integer`)
> The learning network Id.

**userId** (_Required_, `integer`)
> The user Id.

**role** (_Optional_, `text`)
> The user's role in the Learning Network. Can be `member`, `admin` or `invitee`. This is required if the user is currently has no role within the Learning Network.

**watchingBoard** (_Optional_, `boolean`)
> Set the user to watching or not watching the board within the Learning Network.

**interopId** (_Optional_, `text`)
> The user's interop id in the Learning Network. Up to 50 characters.

**welcomeNoShow** (_Optional_, `boolean`)
> Set if the user should see the Learning Network welcome message or not.

# Example Response

```json
{
	"status": {
		"code": 200,
		"message": "Ok",
		"type": "ok",
		"details": null
	},
	"data": true
}
```

# Error Codes