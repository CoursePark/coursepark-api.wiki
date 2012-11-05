# Description

This method is used for enrolling a user into a given course.

# Method & URL

`POST` `https://secure.coursepark.com/api/user/:userId/learning-network/:learningNetworkId/course/:courseId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**role** (_Required_, default="member", `text`)
> The role the user should have in the course. The options are `member` and `assignee`.

**groupId** (_Optional_, `integer`)
> If this is a learning event, it will require a `groupId`.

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
		"id": 5,
		"userId": 1,
		"courseId": 1,
		"learningNetworkId": 1,
		"learningNetworkCourseId": 1,
		"role": "member",
		"groupId": 2
	}
}
```

# Error Codes