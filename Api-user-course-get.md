# Description

This method is for accessing a given user's list of enrolled/created/completed courses.

# Method & URL

`GET` `https://www.coursepark.com/api/user/:userId/course`

`GET` `https://www.coursepark.com/api/user/:userId/course?query=title&page=2&resultsPerPage=10&sort=title&order=asc`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**type** (_Optional_, `text`)
> Filter by the given types. Accepts multiple types either by array or comma-separated string. Leave empty if you don't want to filter by type. Possible types are `online`, `external`, `quiz`, `subscription` and `bundle`.

**role** (_Optional_, `text`)
> Filter by the given roles. Accepts multiple roles either by array or comma-separated string. Leave empty if you don't want to filter by type. Possible types are `member`, `assigned`, `creator`, `invitee` and `assignedOrMember`.

**learningNetworkId** (_Optional_, `integer`)
> Filter by a learning network. Accepts a single learning network ID.

**completed** (_Optional_, `boolean`)
> If `true` will only include courses the user has completed. `false` will only include courses the user has not completed. Leave out if you do not want to filter by this.

**bundledOnly** (_Optional_, `boolean`)
> If `true` will only include `bundledOnly` courses. `false` will only include non `bundledOnly` courses. Leave out if you do not want to filter by this.

**published** (_Optional_, `boolean`)
> If `true` will only include published courses. `false` will only include courses that are not published. Leave out if you do not want to filter by this.

**sourceLearningNetwork** (_Optional_, `boolean`)
> If `true` the sourceLearningNetwork data for each course will also be returned.

**thumbSize** (_Optional_, `integer`)
> If you want the thumbnail paths returned, you will have to specify the desired size. Accepted sizes are `16`, `32`, `64`, `96`, `100`, `128`, `180`, `200` and `256`.

**include** (_Optional_, `text`)
> If you require additional information about each course returned you can request to include `learningNetwork`, `bundledCourses`, `completionDueDate` and `reportRecords`. This can be provided as an array or a simple comma-separated string. Only include this information if it's required as it can considerably slow down the call.

**query** (_Optional_, `text`)
> Provide a search query that will be used to filter `title`, `publisher`, `sourceLearningNetworkName`.

**page** (_Optional_, default=1, `integer`)
> The requested page number.

**resultsPerPage** (_Optional_, default=null, max=100, `integer`)
> The number of results per page.

**sort** (_Optional_, default=created, `string`)
> Sort the results by either `created`, `modified`, `title`, `type`, `expiryDate`.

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
			"id": 31,
			"title": "Test Bundle Individual Course 031",
			"description": "Test Bundle Individual Course Description 031",
			"type": "online",
			"sourceLearningNetwork": {
				"id": 1,
				"title": "LN 001"
			},
			"created": "2011-01-16T06:00:00Z",
			"creationStatus": 1,
			"hasThumb": 1,
			"defaultSubscription": null, 
			"role": "assignee",
			"bundledOnly": 1,
			"thumbBasePath": "http://www.coursepark.com",
			"thumbFullPath": "/uploads/images/courses/32/thumb_31.jpg",
			"learningNetworkCourseBundledOnly": 1,
			"expired": 1,
			"expiryDate": "2012-01-16T06:00:00Z"
		},
		{
			"id": 3,
			"title": "Test Course 003",
			"description": "Test Description 003",
			"type": "online",
			"sourceLearningNetwork": {
				"id": 1,
				"title": "LN 001"
			},
			"created": "2011-01-13T06:00:00Z",
			"creationStatus": 1,
			"hasThumb": 1,
			"defaultSubscription": 1,
			"role": "assignee",
			"bundledOnly": null,
			"thumbBasePath": "http://www.coursepark.com",
			"thumbFullPath": "/uploads/images/courses/32/thumb_3.jpg",
			"learningNetworkCourseBundledOnly": 1,
			"expired": 0,
			"expiryDate": null
		},
		{
			"id": 4,
			"title": "Test Course 004",
			"description": "Test Description 004",
			"type": "online",
			"sourceLearningNetwork": {
				"id": 2,
				"title": "LN 002",
			},
			"created": "2011-01-14T06:00:00Z",
			"creationStatus": 0,
			"hasThumb": null,
			"defaultSubscription": 1,
			"role": "creator",
			"bundledOnly": null, 
			"thumbBasePath": "http://www.coursepark.com",
			"thumbFullPath": "/images/standards/courses/32.png",
			"learningNetworkCourseBundledOnly": 1,
			"expired": 0,
			"expiryDate": "2911-01-14T06:00:00Z"
		}
	]
}
```

# Error Codes