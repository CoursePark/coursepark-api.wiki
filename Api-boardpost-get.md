# Description

This method is for retrieving a single post or a list of the posts within a Learning Network

# Method & URL

`GET` `https://www.coursepark.com/api/board-post/1`

`GET` `https://www.coursepark.com/api/board-post?learningNetworkId=4`

`GET` `https://www.coursepark.com/api/board-post?learningNetworkId=4&include[]=comments&page=2&resultsPerPage=10&sort=priority&order=asc`

# Authentication

ACCESS_PUBLIC: a public method.

# Arguments

**id** (_Optional_, `id`)
> A post ID.

**learningNetworkId** (_Optional_, `integer`)
> The learning network id.

**userId** (_Optional_, `integer`)
> A post author user id to filter by.

**sticky** (_Optional_, `boolean`)
> A sticky status to filter by.

**priority** (_Optional_, `integer`)
> A priority to filter by.

**page** (_Optional_, default=1, `integer`)
> The requested page number.

**resultsPerPage** (_Optional_, default=10, max=100, `integer`)
> The number of results per page.

**sort** (_Optional_, default=created, `string`)
> Sort the results by either `created`, `modified`, `title` or `type`.

**order** (_Optional_, default=desc, `string`)
> Order the results in either `asc` or `desc` order.

**include** (_Optional_, default=null, `text`)
> To include additional info in the return, in an array or comma-separated-string format. Current option is `comments`.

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
			"type": "online",
			"sourceLearningNetwork": {
				"id": 1,
				"title": "LN 001"
			},
			"rating": 8,
			"numRatings": 25,
			"price": 9.99,
			"published": false,
			"thumbFullPath": "http://www.coursepark.com/uploads/images/courses/32/courseImage.jpg"
		},
		{
			"id": 6,
			"title": "Course Title 6",
			"description": "Course Description 6",
			"type": "certification",
			"sourceLearningNetwork": {
				"id": 1,
				"title": "LN 001"
			},
			"rating": 10,
			"numRatings": 125,
			"price": 0,
			"published": true,
			"thumbFullPath": "http://www.coursepark.com/images/standards/courses/32.png"
		}
	]
}
```
# Error Codes