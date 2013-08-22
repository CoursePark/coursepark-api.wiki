# Description

This method is to update course completion status. Currently it is only available for `new_courseBuilder` courses.

# Method & URL

`PUT` `https://www.coursepark.com/api/user/:userId/course/:courseId/report`

`PUT` `https://www.coursepark.com/api/user/course/report/:reportId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**status** (_Optional_, `text`)
> Course completion status. Possible statuses are `Not Attempted`, `Completed`, `Started`, `Aborted`, and `Not Passed`.
> Note: currently for the `new_courseBuilder` courses, the status is retrieved from TinCan.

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
		"id": 5,
		"userId": 2,
		"courseId": 9,
		"attempt": 1,
		"status": "Completed",
		"score": 95,
		"startDate": "2011-01-16T06:00:00Z",
		"endDate": "2011-01-16T06:00:00Z",
		"totalTime": "00:29:04"
	}
}
```

# Example Code

```php
<?php
// provide userId and courseId in url
$request = curl_init('https://www.coursepark.com/api/user/1234/course/5678');

$username = 'myuser'; // must be user email address
$password = 'mypassword'; // must be user password

curl_setopt($request, CURLOPT_HTTPAUTH, CURLAUTH_BASIC);
curl_setopt($request, CURLOPT_USERPWD, $username . ':' . $password);
curl_setopt($request, CURLOPT_TIMEOUT, 5);
curl_setopt($request, CURLOPT_RETURNTRANSFER, true);

$jsonResponse = curl_exec($request);
$arrayResponse = json_decode($jsonResponse, true);

curl_close($request);
```

# Error Codes