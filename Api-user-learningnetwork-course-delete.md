# Description

This method is used for un-enrolling a user from a given course (or learning event).

# Method & URL

`DELETE` `https://secure.coursepark.com/api/user/:userId/learning-network/:learningNetworkId/course/:courseId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

No required or optional arguments.

# Example Response

```json
{
	"status": {
		"code": 200,
		"message": "Ok",
		"type": "ok",
		"details": null
	},
	"data": true
}
```

# Example Code

```php
<?php
// provide userId, learningNetworkId and courseId in url
$request = curl_init('https://secure.coursepark.com/api/user/1234/learning-network/2345/course/3456');

$username = '7608bff3edfbdd4be1598e5221beb425'; // can be your App Key or user email address
$password = '8d362cba7dc87dd2b576be5e28859dac'; // can by your App Secret or user password

curl_setopt($request, CURLOPT_HTTPAUTH, CURLAUTH_BASIC);
curl_setopt($request, CURLOPT_USERPWD, $username . ':' . $password);
curl_setopt($request, CURLOPT_CUSTOMREQUEST, 'DELETE');
curl_setopt($request, CURLOPT_TIMEOUT, 5);
curl_setopt($request, CURLOPT_RETURNTRANSFER, true);

$jsonResponse = curl_exec($request);
$arrayResponse = json_decode($jsonResponse, true);

curl_close($request);
```

# Error Codes