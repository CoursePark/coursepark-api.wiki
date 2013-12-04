# Description

This method is for accessing public course listings or an individual course.

# Method & URL

`GET` `https://www.coursepark.com/api/course`

`GET` `https://www.coursepark.com/api/course/:courseId`

`GET` `https://www.coursepark.com/api/course?type[]=online&type[]=certification&thumbSize=32&page=2&resultsPerPage=10&sort=title&order=asc&include=details,genres`

# Authentication

ACCESS_PUBLIC: a public method.

# Arguments

**id** (_Optional_, `id`)
> A Course ID.

**source** (_Optional_, `text`)
> A course source to filter by.

**type** (_Optional_, `text`)
> The type of course to be retrieved in a comma-separated or array format.  Options are `online`, `external`, `quiz`, `subscription` and `bundle`.

**published** (_Optional_, `boolean`)
> If `true` will only include published courses. `false` will only include courses that are not published. Leave out if you do not want to filter by this.

**thumbSize** (_Optional_,`integer`)
> If you want the thumbnail paths returned, you will have to specify the desired size. Accepted sizes are `16`, `32`, `64`, `96`, `100`, `128`, `180`, `200` and `256`.

**page** (_Optional_, default=1, `integer`)
> The requested page number.

**resultsPerPage** (_Optional_, default=10, max=100, `integer`)
> The number of results per page.

**sort** (_Optional_, default=created, `string`)
> Sort the results by either `created`, `modified`, `title` or `type`.

**order** (_Optional_, default=desc, `string`)
> Order the results in either `asc` or `desc` order.

**include** (_Optional_, default=null, `text`)
> To include additional info in the return, in an array or comma-separated-string format. Current options are `details`, `genres`, 'bundled`.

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
			"thumbFullPath": "http://www.coursepark.com/uploads/images/courses/32/courseImage.jpg",
			"duration": 4,
			"ceuTime": "100",
			"licenseDuration": 12,
			"recommendedBrowsers": null,
			"requiredPlugins": null,
			"requiredSettings": null,
                        "genres": null,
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
			"thumbFullPath": "http://www.coursepark.com/images/standards/courses/32.png",
			"duration": null,			
			"ceuTime": null,
			"licenseDuration": null,
			"recommendedBrowsers": null,
			"requiredPlugins": null,
			"requiredSettings": null,
			"genres": [
			    {
			        "id": 1,
			        "name": "Genre Name 1",
			    },
			    {
			        "id": 1,
			        "name": "Genre Name 2",
			    },
			]
		}
	]
}
```
# Error Codes