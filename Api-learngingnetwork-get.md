# Description

This method is for accessing learning network listings by either learning network ids, a learning network identifier, a learning network name, or learning network keywords.

# Method & URL

`GET` `https://secure.coursepark.com/learning-network/:learningnetworkId`

`GET` `https://secure.coursepark.com/learning-network?id=1,2,3&include=numMembers,numCourses`

`GET` `https://secure.coursepark.com/learning-network?identifier=1`

`GET` `https://secure.coursepark.com/learning-network?name=Public%20Learning%20Network`

`GET` `https://secure.coursepark.com/learning-network?query=n0th1ng_t0_s33`

# Authentication

**ACCESS_PUBLIC:** a public method.

# Arguments

**id** (_Optional_, `text`)
> A list of learning network IDs in a comma-separated or array format.

**identifier** (_Optional_, `text`)
> Learning Network Identifier OR integer Identifier ID. 

**name** (_Optional_, `text`)
> Learning Network name to match against.

**query** (_Optional_, `text`)
> Search keywords on learning network keywords column.

**include** (_Optional_, `text`)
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