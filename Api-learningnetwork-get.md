# Description

This method is for accessing learning network listings by either learning network ids, a learning network identifier, a learning network name, or learning network keywords.

# Method & URL

`GET` `https://www.coursepark.com/api/learning-network/:learningnetworkId`

`GET` `https://www.coursepark.com/api/learning-network?id=1,2,3&include=numMembers,numCourses`

`GET` `https://www.coursepark.com/api/learning-network?identifier=1`

`GET` `https://www.coursepark.com/api/learning-network?name=Public%20Learning%20Network`

`GET` `https://www.coursepark.com/api/learning-network?query=n0th1ng_t0_s33`

# Authentication

**ACCESS_PUBLIC:** A public method. To access `description`, `welcomeMsg`, `numMembers` and `numCourses` you will need permission to view the Learning Network. Access using User authentication or App authentication (Apps have access to a user's created LNs).

# Arguments

**id** (_Optional_, default=null, `text`)
> A learning network ID or a list of learning network IDs in a comma-separated or array format.

**identifier** (_Optional_, default=null, `text`)
> Learning network identifier OR identifier ID. 

**name** (_Optional_, default=null, `text`)
> Learning network name.

**query** (_Optional_, default=null, `text`)
> Learning network keywords.

**thumbSize** (_Optional_, default=null, `integer`)
> If you want the thumbnail paths returned, you will have to specify the desired size. Accepted sizes are `16`, `32`, `64`, `96`, `100`, `128`, `180`, `200` and `256`.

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
			"visibility": "private",
			"thumbFullPath": "https://coursepark.com/images/standards/trainingarea/16.png",
			"welcomeMsg": "Sample welcome message here.",
			"description": "Private Learning Network Description",
			"numMembers": 25,
			"numCourses": 10,
			"plan": : {
                		"key": "free_corporate",
                		"name": "Free Corporate"
           		 }
		},
		{
			"id": 2,
			"name": "Public Learning Network",
			"identifier": "identifier 456",
			"visibility": "public",
			"thumbFullPath": "https://coursepark.com/images/standards/trainingarea/16.png",
			"welcomeMsg": "Sample welcome message here.",
			"description": "Public Learning Network Description",
			"numMembers": 5,
			"numCourses": 1,
			"plan": : {
                		"key": "free_courseprovider",
                		"name": "Free CourseProvider"
           		 }
		}
	]
}
```

# Error Codes