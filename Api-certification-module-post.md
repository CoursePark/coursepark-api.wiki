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
		"topic" : [ 
	            {
		        "id": 1,
		        "name": "topic title 1",
		        "course" : [
	                    {
		                "id": 1,
		                "title": "course title 1",
	                    }
	                    {
		                "id": 2,
		                "title": "course title 2",
	                    }
                       ]
                    }
                    {
		        "id": 2,
		        "name": "topic title 2",
		        "course" : [
	                    {
		                "id": 3,
		                "title": "course title 3",
	                    }
	                ]
                    }
               ]
	} 
}
```

# Error Codes