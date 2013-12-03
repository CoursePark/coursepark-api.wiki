# Description

This method is for checking the user and follower relationship.

# Method & URL

`GET` `https://www.coursepark.com/api/user/:userId/follower/:followId`

# Authentication

ACCESS_USER_REQUIRED: Method requires a logged in user.

# Arguments

**userId** (_Optional_, `id`)
> A user ID.

**followerId** (_Optional_, `id`)
> A follower ID.

**avatarSize** (_Optional_, default=null, `integer`)
> If you want the user avatarSize paths returned, you will have to specify the desired size. Accepted sizes are `16`, `32`, `64`, `96`, `100`, `128`, `180`, `200` and `256`.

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
			"user": {
                              "id": 10003,
                              "firstname": "Mary",
                              "lastname": "Smithe",
                              "avatarFullPath": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=200&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F200.png&r=pg",
                        },
			"follower": {
                              "id": 10003,
                              "firstname": "John",
                              "lastname": "Smithe",
                              "avatarFullPath": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=200&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F200.png&r=pg",
                        },
			"created": "2012-07-01T00:00:00Z"
	}
}
```
# Error Codes