# Description

This method is for updating a given learning network.

# Method & URL

`PUT` `https://secure.coursepark.com/api/learning-network/:learningnetworkId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**campusProductStructureId** (_Optional_, `integer`)
> The learning network campusProductStructureId.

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
		"campusProductStructureId": 10001		
	}
}
```

# Error Codes