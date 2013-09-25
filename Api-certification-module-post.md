# Description

This method is for creating a module within a certification.

# Method & URL

`POST` `https://www.coursepark.com/api/certification/:certificationId/module`

# Authentication

**ACCESS_USER_REQUIRED:** Method requires a logged in user.

# Arguments

**name** (_Required_, `text`)
> The name for the new moudle.

**topics** (_Optional_, `array`)
> The topics array. Provide items in the order you wish them to appear. i.e. $topics('name', 'required', $courses) $courses('id')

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
		"numTopicRequired": 2,
		"topics" : [ 
	            {
		        "id": 1,
		        "name": "topic title 1",
		        "courses" : [
	                    {
		                "id": 1,
		                "courseId": 111,
		                "courseTitle": "course title 111",
	                    }
	                    {
		                "id": 2,
		                "courseId": 222,
		                "courseTitle": "course title 222",
	                    }
                       ]
                    }
                    {
		        "id": 2,
		        "name": "topic title 2",
		        "courses" : [
	                    {
		                "id": 3,
		                "courseId": 333,
		                "courseTitle": "course title 333",
	                    }
	                ]
                    }
               ]
	} 
}
```

# Error Codes