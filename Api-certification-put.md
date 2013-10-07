# Description

This method is for updating a certification module orders or for enabling/disabling the lockstep function.

# Method & URL

`PUT` `https://www.coursepark.com/api/certification/:certificationCourseId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Access using User authentication

# Arguments

**moduleOrder** (_Optional_, `array`)
> The list of module IDs in order.

**lockstep** (_Optional_, `boolean`)
> `true` to enable and `false` to disable the lockstep function for the certification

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
		"name": "Certification Course Name",
                "lockstep": 1,
		"modules": [
			{
				"id": 100,
				"name": "First Module Name",
				"description": "First Module Description"
			},
			{
				"id": 200,
				"name": "Second Module Name",
				"description": "Second Module Description"
			}
		]
	}
}
```

# Error Codes