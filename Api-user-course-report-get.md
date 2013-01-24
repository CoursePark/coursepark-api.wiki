# Description

This method is to retrieve user report records.

# Method & URL

`GET` `https://secure.coursepark.com/api/user/:userId/course/report`

`GET` `https://secure.coursepark.com/api/user/:userId/course/:courseId`

`GET` `https://secure.coursepark.com/api/user/course/report/:reportId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**current** (_Optional_, `boolean`)
> If `true` will only include the latest report record. `false` will return all matched records. Leave out if you do not want to filter by this.

**newestCompleted** (_Optional_, `boolean`)
> If `true` will only include the newest completed reportRecord. `false` will return all matched records. Leave out if you do not want to filter by this.

**status** (_Optional_, `text`)
> Filter by the given completion status. Accepts multiple status either by array or comma-separated string. Possible statuses are `Not Attempted`, `Completed`, `Started`, `Aborted`, and `Not Passed`.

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
			"id": 5,
			"courseId": 9,
			"attempt": 1,
			"status": "Completed",
			"score": 95,
			"startDate": "2011-01-16T06:00:00Z",
			"endDate": "2011-01-16T06:00:00Z",
			"totalTime": "00:29:04"
		},
		{
			"id": 1,
			"courseId": 11,
			"attempt": 1,
			"status": "Not Passed",
			"score": null,
			"startDate": "2011-01-16T06:00:00Z",
			"endDate": "2011-01-16T06:00:00Z",
			"totalTime": "00:29:04"
		}
	]
}
```

# Error Codes