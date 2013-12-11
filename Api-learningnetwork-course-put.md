# Description

This method is to update learning network course price. If you are an Admin of a parent Learning Network, you can use this method to update the learning network course price to your child Learning Networks.

# Method & URL

`PUT` `https://www.coursepark.com/api/learning-network/:learningNetworkId/course/:courseId`

`PUT` `https://www.coursepark.com/learning-network/course`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**learningNetworkCourseId** (_Optional_, `integer`)
> The learning network course Id. Note: you can directly pass in learningNetworkCourseId instead of indicating learningNetworkId and courseId in the URL.


**price** (_Optional_, `float`)
> The price for the learning network course

**courseOnlyAvailWithinCert** (_Optional_, `boolean`)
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
		"originLearningNetworkId": 80,
		"price": 19.99,
	}
}
```

# Error Codes