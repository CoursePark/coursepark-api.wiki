# Description

This method is for retrieving user notifications.

# Method & URL

`GET` `https://www.coursepark.com/api/user/:userId/notification`

`GET` `https://www.coursepark.com/api/user/:userId/notification?key=course.assigned`

# Authentication

ACCESS_USER_REQUIRED: Method requires a logged in user.

# Arguments

**userId** (_Required_, `id`)
> A user id.

**key** (_Optional_, `string`)
> The notification key.

**type** (_Optional_, `text`)
> The notification type in an array or comma-separated-string format. Types are `error`, `success`, `post`, and `note`.

**page** (_Optional_, default=1, `integer`)
> The requested page number.

**resultsPerPage** (_Optional_, default=10, max=100, `integer`)
> The number of results per page.

**sort** (_Optional_, default=created, `string`)
> Sort the results by `created.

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
			"key": "course.assigned",
			"type": "success",
			"title": "Course Assignment",
			"phrase": "<strong>MyFirst1 MyLast1</strong> has assigned you the course <strong>Test Course</strong> in Learning Network <strong>My LN</strong>.",
			"link": "http://www.coursepark.com/course/index/show/id/1/learningNetworkId/1/referrerLnId/1",
			"details": [
			    {
			        "user_id": 1,
			        "trainingareacourse_id": 3,
			        "trainingarea_id": 2,
			        "course_id": 4,
                            }
			],
			"created": "2011-08-08T11:00:00Z",
		    },
		    {
			"id": 2,
			"key": "course.unassigned",
			"type": "error",
			"title": "Course Unassignment",
			"phrase": "You are no longer registered in <strong>Test Course%</strong>.",
			"link": "https://www.coursepark.local/learningnetwork/courses/index/id/1",
			"details": [
			    {
			        "user_id": 1,
			        "trainingarea_id": 5,
			        "course_id": 6,
                            }
			],
			"created": "2011-08-07T11:00:00Z",
		    }
	]
}
```
# Error Codes