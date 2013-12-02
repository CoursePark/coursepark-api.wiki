# Description

This method is for rating and provide a feedback for a course. When a user course rating has existed, the api will update an existing course rating record.

# Method & URL

`POST` `https://www.coursepark.com/api/course/:courseId/user/:userId/feedback`

# Authentication

ACCESS_USER_REQUIRED: Method requires a logged in user.

# Arguments

**rating** (_Required_, `float`)
> The rate ranging from 0.0 to 5.0.

**body** (_Optional_, `text`)
> The user feedback for the given course.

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
	            "courseId": 1,
		    "rating": 9.5,
		    "body": "A great course",
		    "userId": 10001,
		    "created": "2011-08-08T11:00:00Z",
		    "modified": "2011-09-08T11:00:00Z",
	}
}
```

# Error Codes