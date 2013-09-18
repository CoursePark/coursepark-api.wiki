# Description

This method is for creating a module within a certification.

# Method & URL

`POST` `https://www.coursepark.com/api/certification/:certificationId/module`

# Authentication

**ACCESS_USER_REQUIRED:** Method requires a logged in user.

# Arguments

**learningNetworkId** (_Required_, `integer`)
> The learningNetworkId for the certification.

**name** (_Required_, `text`)
> The name for the new moudle.

**courses** (_Optional_, `array`)
> The courses array for the module. i.e. courseId, courseName, seqNo, required

**description** (_Optional_, `text`)
> The text description for the new moudle.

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
		"id": 2,
		"certificationId": 11,
		"name": "new module name",
		"description": "new module description",
		"type": "completion",
		"numTopicRequired": 5,
		"courses" :  
	        {
		    "courseId": 2,
		    "courseName": "course 2 title",
		    "seqNo" : 1,
	        }
	        {
		    "courseId": 3,
		    "courseName": "course 3 title",
		    "seqNo" : 2,
	        }
	}
}
```

# Error Codes