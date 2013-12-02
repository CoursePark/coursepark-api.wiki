# Description

This method is for retrieving feedback on a course.

# Method & URL

`GET` `https://www.coursepark.com/api/course/:courseId/user/feedback`

`GET` `https://www.coursepark.com/api/course/:courseId/user/:userId/feedback`

# Authentication

ACCESS_USER_REQUIRED: Method requires a logged in user.

# Arguments

**courseId** (_Required_, `id`)
> A courseid.

**userId** (_Optional_, `id`)
> A user id.

**page** (_Optional_, default=1, `integer`)
> The requested page number.

**resultsPerPage** (_Optional_, default=10, max=100, `integer`)
> The number of results per page.

**sort** (_Optional_, default=created, `string`)
> Sort the results by `created`, `modified`, or `rating`.

**order** (_Optional_, default=desc, `string`)
> Order the results in either `asc` or `desc` order.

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
	"data": [
		    {
			"courseId": 1,
			"rating": 9.5,
			"body": "A great course",
			"user": {
                              "id": 10001,
                              "firstname": "John",
                              "lastname": "Smithe",
                              "avatarFullPath": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=200&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F200.png&r=pg",
                        },	 		
			"created": "2011-08-08T11:00:00Z",
			"modified": "2011-09-08T11:00:00Z",
		    },
		    {
			"courseId": 1,
			"rating": 9.5,
			"body": "A great course 2",
			"user": {
                              "id": 10003,
                              "firstname": "Mary",
                              "lastname": "Smithe",
                              "avatarFullPath": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=200&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F200.png&r=pg",
                        },		
			"created": "2011-07-08T11:00:00Z",
			"modified": "2011-09-08T11:00:00Z",
		    },
	]
}
```
# Error Codes