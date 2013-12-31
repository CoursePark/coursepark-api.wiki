# Description

This method is to retrieve a list of courses in a learning network.

# Method & URL

`GET` `https://www.coursepark.com/learning-network/:learningnetworkId/course/:courseId`

`GET` `https://www.coursepark.com/learning-network/:learningnetworkId/course?type=external&thumbSize=32`

`GET` `https://www.coursepark.com/learning-network/:learningnetworkId/course?type[]=online&type[]=external&thumbSize=32`

`GET` `https://www.coursepark.com/learning-network/:learningnetworkId/course?type=online,quiz,external,subscription&published=1`

`GET` `https://www.coursepark.com/learning-network/:learningnetworkId/course?type=online&query=title&page=2&resultsPerPage=10&sort=rating&order=asc`

# Authentication

**ACCESS_PUBLIC:** a public method.
* Note: To retrieve a list of courses in a private learning network, it is required to log-in as a user, an app or a learning network that has the access right to the LN. 

# Arguments

**type** (_Optional_, default = array('online', 'bundle'), `text`)
> The type of course to be retrieved in a comma-separated or array format.  Options are `online`, `external`, `quiz`, `subscription`, `certification` and `bundle`.

**published** (_Optional_, `boolean`)
> If `true` will only include published courses. `false` will only include courses that are not published. Leave out if you do not want to filter by this.

**thumbSize** (_Optional_, default=null, `integer`)
> If you want the thumbnail paths returned, you will have to specify the desired size. Accepted sizes are `16`, `32`, `64`, `96`, `100`, `128`, `180`, `200` and `256`.

**query** (_Optional_, `text`)
> Provide a search query that will be used to filter `title`, `publisher`, `sourceLearningNetworkName`.

**page** (_Optional_, default=1, `integer`)
> The requested page number.

**resultsPerPage** (_Optional_, default=null, max=100, `integer`)
> The number of results per page.

**sort** (_Optional_, default=created, `string`)
> Sort the results by either `created`, `title`, `rating`, `numRatings`, `published`.

**order** (_Optional_, default=desc, `string`)
> Order the results in either `asc` or `desc` order.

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
			"type": "online",
			"description": "Course Description 1",
			"sourceLearningNetwork": {
				"id": 1,
				"title": "LN 001"
			},
			"rating": 2.5,
			"numRatings": 25,
			"price": 9.99,
			"numSeats": 10,
			"published": false,
			"bundledOnly": false,
			"hasThumb": true,
			"thumbFullPath": "https://www.coursepark.com/uploads/images/courses/32/courseImage.jpg"
		},
		{
			"id": 6,
			"title": "Course Title 6",
			"description": "Course Description 6",
			"type": "online",
			"sourceLearningNetwork": {
				"id": 1,
				"title": "LN 001"
			},
			"rating": 5.0,
			"numRatings": 125,
			"price": 0,
			"numSeats": null,
			"published": true,
			"bundledOnly": true,
			"hasThumb": false,
			"thumbFullPath": "https://www.coursepark.com/images/standards/courses/32.png"
		}
	]
}
```

# Error Codes