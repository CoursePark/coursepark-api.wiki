# Description

This method is for accessing learning network listings by either learning network ids, a learning network identifier, a learning network name, or learning network keywords.

# Method & URL

`GET` `https://secure.coursepark.com/api/learning-network/:learningnetworkId`

`GET` `https://secure.coursepark.com/api/learning-network?id=1,2,3&include=numMembers,numCourses`

`GET` `https://secure.coursepark.com/api/learning-network?identifier=1`

`GET` `https://secure.coursepark.com/api/learning-network?name=Public%20Learning%20Network`

`GET` `https://secure.coursepark.com/api/learning-network?query=n0th1ng_t0_s33`

# Authentication

**ACCESS_PUBLIC:** a public method.

# Arguments

**id** (_Optional_, default=null, `text`)
> A learning network ID or a list of learning network IDs in a comma-separated or array format.

**identifier** (_Optional_, default=null, `text`)
> Learning network identifier OR identifier ID. 

**name** (_Optional_, default=null, `text`)
> Learning network name.

**query** (_Optional_, default=null, `text`)
> Learning network keywords.

**include** (_Optional_, default=null, `text`)
> To include additional info in the return, in an array or comma-separated-string format. Options are `numMembers` and `numCourses`.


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
			"name": "Private Learning Network",
			"identifier": "identifier 123",
			"type": "online",
			"description": "Private Learning Network Description",
			"numMembers": 25,
			"numCourses": 10
		},
		{
			"id": 2,
			"name": "Public Learning Network",
			"identifier": "identifier 456",
			"type": "online",
			"description": "Public Learning Network Description",
			"numMembers": 5,
			"numCourses": 1
		}
	]
}
```

# Error Codes