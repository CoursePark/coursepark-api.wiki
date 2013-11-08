# Description

This method can be used for adding a course to a given Learning Network. If you are an Admin of a parent Learning Network, you can use this method to add a course to your child Learning Networks.

# Method & URL

`POST` `https://www.coursepark.com/api/learning-network/:learningNetworkId/course/:courseId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**originLearningNetwork** (_Optional_, `integer`)
> The parent Learning Network Id that added the course to the given Learning Network.

**courseOnlyAvailWithinCert ** (_Optional_, `boolean`)
>  A flag for certifications. If it's set to true, the courses within the certification will not appear on the Learning Network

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
		"courseId": 2,
		"learningNetworkId": 2,
		"numSeats": 0,
		"originLearningNetworkId": 80
	}
}
```

# Error Codes