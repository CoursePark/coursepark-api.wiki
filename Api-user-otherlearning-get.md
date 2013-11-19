# Description

This method is for getting a list of all Other Learning records given a user or a single record by otherLearningId.

# Method & URL

`GET` `https://www.coursepark.com/api/user/:userId/other-learning`

`GET` `https://www.coursepark.com/api/user/:userId/other-learning/:otherLearningId`

# Authentication

ACCESS_USER_REQUIRED: Method requires a logged in user.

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
	"data": [
		    {
			"id": 1,
			"userId": 1,
			"title": "Edmodocon12",
			"type": "E-Learning",
			"completed": "2012-06-01T00:00:00Z",
			"hours": 36.00,
			"organization": "P.I.E.C.E.S. Canada",
			"grade": "Pass",
			"notes": "Attended Ceric workshop",
		     },
		     {
			"id": 2,
			"userId": 1,
			"title": "Edmodocon12",
			"type": "E-Learning",
			"completed": "2012-09-01T00:00:00Z",
			"hours": 48.00,
			"organization": "P.I.E.C.E.S. Canada",
			"grade": "Pass",
			"notes": "Attended Ceric workshop advance",
		     }
	]
}
```

# Error Codes