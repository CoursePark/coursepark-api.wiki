# Description

This method can be used for adding a course to a given Learning Network.

# Method & URL

`POST` `https://secure.coursepark.com/api/learning-network/:learningNetworkId/course/:courseId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**learningNetworkIds** (_Optional_, `array`)
> An array of learning network Ids that the course is going to be added to.

**originLearningNetwork** (_Optional_, `integer`)
> The origin learning network Id.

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
		"originLearningNetworkId": null
	}
}
```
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
			"id": 1,
			"courseId": 2,
			"learningNetworkId": 2,
			"numSeats": 0,
			"originLearningNetworkId": 1
		}
		{
			"id": 5,
			"courseId": 2,
			"learningNetworkId": 3,
			"numSeats": 10,
			"originLearningNetworkId": 1
		}
	]
}
```

# Error Codes