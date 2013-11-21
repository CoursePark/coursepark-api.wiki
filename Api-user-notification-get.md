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
			"phrase": {
                              "title": "Course Assignment",
                              "content": "<strong>%user_name%</strong> has assigned you the course <strong>%trainingareacourse_name%</strong> in Learning Network <strong>%trainingarea_name%</strong>.",
                              "action": "#learningNetworkCourse"
                        },		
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
			"phrase": {
                              "title": "Course Unassignment",
                              "content": "You are no longer registered in <strong>%trainingareacourse_name%</strong>.",
                              "action": "#learningNetwork"
                        },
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