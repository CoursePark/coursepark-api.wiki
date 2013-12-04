# Description

This method is for checking a user/follower relationship or to retrieve a list of followings and followers given a user id.

# Method & URL

`GET` `https://www.coursepark.com/api/user/:userId/follower/:followId` (to get user and follower information)

`GET` `https://www.coursepark.com/api/user/:userId/follower` (to get a list of followers)

`GET` `https://www.coursepark.com/api/user/follower/:followId` (to get a list of followings)

# Authentication

ACCESS_USER_REQUIRED: Method requires a logged in user.

# Arguments

**userId** (_Optional_, `id`)
> A user ID.

**followerId** (_Optional_, `id`)
> A follower ID.

**avatarSize** (_Optional_, default=null, `integer`)
> If you want the user avatarSize paths returned, you will have to specify the desired size. Accepted sizes are `16`, `32`, `64`, `96`, `100`, `128`, `180`, `200` and `256`.

**page** (_Optional_, default=1, `integer`)
> The requested page number.

**resultsPerPage** (_Optional_, default=10, max=100, `integer`)
> The number of results per page.

**sort** (_Optional_, default=created, `string`)
> Sort the results by either `firstname` or `lastname`.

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
		        "user": {
			    "id": 10001,
			    "firstname": "John",
			    "lastname": "Smithe",
		        },
		        "created": "2012-07-01T00:00:00Z",
	            },
	            {
		        "user": {
			    "id": 10002,
			    "firstname": "John",
			    "lastname": "Smithe",
		        },
		        "created": "2012-07-01T00:00:00Z",
	            }
                ]
}
```
# Error Codes