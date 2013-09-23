# Description

This method is for updating a certification module orders.

# Method & URL

`PUT` `https://www.coursepark.com/api/certification/:certificationId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Access using User authentication

# Arguments

**order** (_Required_, `array`)
> The list of module IDs in order.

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
		"name": "Certification Name",
		"numModules": 2,
		"modules": 
		{
			"id": 100,
			"name": "First Module Name",
			"description": "First Module Description",
			"sequence": 1,
		}
		{
			"id": 200,
			"name": "Second Module Name",
			"description": "Second Module Description",
			"sequence": 2,
		}
	}
}
```

# Error Codes