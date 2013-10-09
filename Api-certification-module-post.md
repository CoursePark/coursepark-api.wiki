# Description

This method is for creating a module within a certification.

# Method & URL

`POST` `https://www.coursepark.com/api/certification/:certificationCourseId/module`

# Authentication

**ACCESS_USER_REQUIRED:** Method requires a logged in user.

# Arguments

**name** (_Required_, `text`)
> The name for the new module.

**lockstep** (_Required_, default=false, `boolean`)
> `true` to enable and `false` to disable the lockstep function for the certification set

**numTopicsRequired** (_Required_, default=0, `integer`)
> The number of topics required in this set.

**topics** (_Optional_, `array`)
> The topics array. Provide items in the order you wish them to appear. i.e. $topics('name', $courses) $courses('id')

**description** (_Optional_, `text`)
> The text description for the new module.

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
                "lockstep": true,
		"numTopicsRequired": 2,
		"topics" : [ 
	            {
		        "id": 1,
		        "name": "topic title 1",
		        "courses" : [
	                    {
		                "id": 111,
		                "title": "course title 111",
	                    }
	                    {
		                "id": 222,
		                "title": "course title 222",
	                    }
                       ]
                    }
                    {
		        "id": 2,
		        "name": "topic title 2",
		        "courses" : [
	                    {
		                "id": 333,
		                "title": "course title 333",
	                    }
	                ]
                    }
               ]
	} 
}
```

# Error Codes