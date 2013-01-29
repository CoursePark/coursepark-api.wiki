# Description

This method is to retrieve a list of courses in a learning network.

# Method & URL

`GET` `https://secure.coursepark.com/learning-network/:learningnetworkId/course`

`GET` `https://secure.coursepark.com/learning-network/:learningnetworkId/course?type=external&thumbSize=32`

`GET` `https://secure.coursepark.com/learning-network/:learningnetworkId/course?type[]=online&type[]=external&thumbSize=32`

`GET` `https://secure.coursepark.com/learning-network/:learningnetworkId/course?type=online,quiz,external,subscription&published=1`

# Authentication

**ACCESS_PUBLIC:** a public method.
* Note: To retrieve a list of courses in a private learning network, it is required to log-in as a user, an app or a learning network that has the access right to the LN. 

# Arguments

**type** (_Optional_, default = array('online', 'bundle'), `text`)
> The type of course to be retrieved in a comma-separated or array format.  Options are `online`, `external`, `quiz`, `subscription` and `bundle`.

**published** (_Optional_, `boolean`)
> If `true` will only include published courses. `false` will only include courses that are not published. Leave out if you do not want to filter by this.

**thumbSize** (_Optional_, default=null, `integer`)
> If you want the thumbnail paths returned, you will have to specify the desired size. Accepted sizes are `16`, `32`, `64`, `96`, `100`, `128`, `180`, `200` and `256`.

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
			"title": "Course Title 1",
			"description": "Course Description 1",
			"sourceLearningNetwork": {
				"id": 1,
				"title": "LN 001"
			},
			"rating": 2.5,
			"numRatings": 25,
			"price": 9.99,
			"published": false,
			"thumbFullPath": "http://www.coursepark.com/uploads/images/courses/32/courseImage.jpg"
		},
		{
			"id": 6,
			"title": "Course Title 6",
			"description": "Course Description 6",
			"sourceLearningNetwork": {
				"id": 1,
				"title": "LN 001"
			},
			"rating": 5.0,
			"numRatings": 125,
			"price": 0,
			"published": true,
			"thumbFullPath": "http://www.coursepark.com/images/standards/courses/32.png"
		}
	]
}
```

# Error Codes