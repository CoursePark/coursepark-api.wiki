# Description

This method is to generate the member or course report for a learning network.

# Method & URL

`GET` `https://www.coursepark.com/api/1.1/learning-network/:learningnetworkId/report?userId=1&startDate=2005-04-20&role[]=member&role[]=admin`

`GET` `https://www.coursepark.com/api/1.1/learning-network/:learningnetworkId/report?courseId=1,2&status=Completed&type=online&gradeFrom=70&gradeTo=90`

# Authentication

ACCESS_LOGIN_REQUIRED: Method requires a logged in user or app.

# Arguments

**userId** (_Optional_, default = null, `text`)
> A list of users to be included in the report in a comma-separated or array format.

**courseId** (_Optional_, default = null, `text`)
> A list of courses to be included in the report in a comma-separated or array format.

**role** (_Optional_, default=null, `text`)
> A filter to filter by a user learning network role in a comma-separated or array format. Accepted roles are `admin`, `member`, `invitee`.

**status** (_Optional_, default=null, `text`)
> A filter to filter by course completion status. Accepted statuses are `Not Attempted`, `Completed`, `Started`, `Aborted`, `Not Passed`

**type** (_Optional_, default=null, `text`)
> A filter to filter by course type. Accepted types are `online`, `external`, `quiz`, `subscription`, `bundle`, `certification`

**startDate** (_Optional_, default = null, `text`)
> A filter for the start date range.

**endDate** (_Optional_, default = null, `text`)
> A filter for the end date range.

**joinDateFrom** (_Optional_, default = null, `text`)
> A filter to filter member join the LN date

**joinDateTo** (_Optional_, default = null, `text`)
> A filter to filter member join the LN date.

**gradeFrom** (_Optional_, default = null, `text`)
> A filter to filter by the grade.

**gradeTo** (_Optional_, default = null, `text`)
> A filter to filter by the grade.

**page** (_Optional_, default=1, `integer`)
> The requested page number.

**resultsPerPage** (_Optional_, default=null, max=100, `integer`)
> The number of results per page.

**sort** (_Optional_, default=lastname, `string`)
> Sort the results by either `firstname`, `lastname`, `title`, `attempt`.

**order** (_Optional_, default=asc, `string`)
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
			"interopId": "10001",
			"report": {
			    "id": 1,
			    "status": "Completed",
			    "score": 90,
			    "startDate": "2014-03-20T16:31:49Z",
			    "endDate": "2014-03-20T18:31:49Z",
			    "totalTime": "02:00",
			    "attempt": 1,
			    "registrationId": "aaa-bbb1",
			    "user": {
			        "id": 1,
			        "firstname": "Tom",
			        "lastname": "Smithe",
			        "confirmed": true,
			        "email": "user@coursepark.com"
			    },
			    "course": {
			        "id": 1,
			        "title": "Course Title",
			        "type": "online"
			    }
			}	
		},
	]
}
```

# Error Codes