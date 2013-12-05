# Description

This API is for getting the user's current session data if it exists.

# Method & URL

`GET` `https://www.coursepark.com/api/user/login`

# Authentication

ACCESS_PUBLIC: a public method.

# Arguments

No required or optional arguments.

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
		"email": "user@coursepark.com",
		"firstname": "user firstname",
		"lastname": "user lastname",
		"publicProfile": true,
		"avatarFullPaths": {
                    "16": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=16&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F16.png&r=pg",
                    "32": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=32&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F32.png&r=pg",
                    "64": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=64&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F64.png&r=pg",
                    "96": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=96&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F96.png&r=pg",
                    "100": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=100&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F100.png&r=pg",
                    "128": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=128&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F128.png&r=pg",
                    "180": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=180&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F180.png&r=pg",
                    "200": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=200&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F200.png&r=pg",
                    "256": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=256&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F256.png&r=pg",
		},
	} 
}
```

# Error Codes