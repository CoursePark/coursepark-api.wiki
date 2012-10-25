# Description

This method is for creating course reports for a given user.

# Method & URL

`POST` `https://secure.coursepark.com/api/user/:userId/course/:courseId/report`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**attempt** (_Required_, default="1", `integer`)
> The attempt number for the given report.

**status** (_Required_, default="Not Attempted", `text`)
> The current status for the user in the given course. Options are `Not Attempted`, `Aborted`, `Completed`, `Started` and `Not Passed`.

**score** (_Optional_, `text`)
> The score the user achieved in the course for this attempt.

**organization** (_Optional_, `text`)
> The organization for the report.

**description** (_Optional_, `text`)
> The description for the report.

**bookmarkUrl** (_Optional_, `text`)
> The bookmark URL for the report.

**courseType** (_Optional_, default="online", `text`)
> The type of course the report is for. Options are `online`, `quiz` and `external`.

**startDate** (_Optional_, `datetime`)
> The date the user started the given course. Accepted format is `MM-DD-YYYY HH:MM:SS`.

**endDate** (_Optional_, `datetime`)
> The date the user finished the current attempt for the course. Accepted format is `MM-DD-YYYY HH:MM:SS`.

**totalTime** (_Optional_, `text`)
> The total time spent in the course for this report.

**bestAttempt** (_Optional_, default="false", `boolean`)
> Is `true` when this attempt is the best attempt for the current user for the current course. `false` otherwise.

**completionAgreement** (_Optional_, default="false", `boolean`)
> The completion agreement for the report.

**useOldCourseRevisionSince** (_Optional_, `datetime`)
> Use the old course revision since given date. Accepted format is `MM-DD-YYYY HH:MM:SS`.

**groupId** (_Optional_, `integer`)
> If this is a learning event, it will need a `groupId`.

# Example Response

```json
{
	"status": {
		"code": 200,
		"message": "Ok",
		"type": "ok",
		"details": null
	},
	"data": {
		"id": 4,
		"userId": 2,
		"courseId": 1,
		"attempt": 2,
		"status": "Completed",
		"score": "99",
		"organization": "organization desc",
		"description": "description desc",
		"bookmarkUrl": "http://www.google.com",
		"courseType": "quiz",
		"created": "2012-10-24 16:21:46",
		"modified": "2012-10-24 16:21:46",
		"startDate": "2012-11-02 09:00:00",
		"endDate": "2012-11-02 10:00:00",
		"totalTime": "01:17:16",
		"groupId": 1,
		"bestAttempt": 1,
		"completionAgreement": 1,
		"useOldCourseRevisionSince": "2012-10-16 15:00:50"
	}
}
```

# Error Codes