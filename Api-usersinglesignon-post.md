# Description

This method provides authorized third-party applications with single sign on.

# Method & URL

`POST` `https://secure.coursepark.com/api/user-single-sign-on`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in superadmin user.

# Arguments

**email** (_Required_, `text`)
> The email address for the user in CoursePark. If it doesn't already exist in CoursePark, it will be added.

**campusUID** (_Required_, `integer`)
> The campus user ID for the given user.

**firstname** (_Optional_, `text`)
> The first name for the given user. Required if user is not already in CoursePark.

**lastname** (_Optional_, `text`)
> The last name for the given user. Required if user is not already in CoursePark.

**learningNetworkId** (_Optional_, `integer`)
> The Learning Network ID that the user will be added to during the single sign on process.

**courseId** (_Optional_, `integer`)
> The Course ID that the user will be enrolled into during the single sign on process.

**source** (_Optional_, `text`)
> Simple text source that will describe how the user was initially created in CoursePark. This is only updated if the user doesn't already exist in CoursePark.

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
		"userId": 1,
		"email": "newguy@example.com",
		"campusUID": 1235,
		"onetimeLoginCode": "1a79a4d60de6718e8e5b326e338ae533",
		"flagUserCreated": true,
		"flagUserActivated": true
	}
}
```

# Error Codes