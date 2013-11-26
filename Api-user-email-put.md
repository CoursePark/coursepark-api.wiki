# Description

This API is used for altering a user's primary email address.

# Method & URL

`PUT` `https://www.coursepark.com/api/user/:userId/email/:emailId`

# Authentication

ACCESS_USER_REQUIRED: Method requires a logged in user.

# Arguments

**primary** (_Optional_, default=null, `boolean`)
> To set an email to primary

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
		"userId": 1,
                "email": "use@coursepark.com",
		"confirmed": true,
		"primary": true
        }
}
```

# Error Codes