# Description

This API is used for user signup.

# Method & URL

`POST` `https://www.coursepark.com/api/user`

# Authentication

ACCESS_PUBLIC: a public method.

# Arguments

**firstname** (_Required_, `text`)
> The user first name.

**lastname** (_Required_, `text`)
> The user last name.

**email** (_Required_, `text`)
> The user email.

**password** (_Required_, `text`)
> The user password.

**language** (_Optional_, default='en', `text`)
> The user language Language id or language shortname

**publicProfile** (_Optional_, default=true, `text`)
> The user profile is set to public or not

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
		"firstname": "user firstname",
		"lastname": "user lastname",
		"email": "user@coursepark.com",
		"language": {
	            "shortname": "fr",
	            "name": "French"
		},
		"publicProfile": true,
	} 
}
```

# Error Codes