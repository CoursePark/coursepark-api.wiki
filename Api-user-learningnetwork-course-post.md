# Description

This method is used for enrolling a user into a given course.

# Method & URL

`POST` `https://secure.coursepark.com/api/user/:userId/learning-network/:learningNetworkId/course/:courseId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Access using User authentication or App authentication (App `is_Admin` flag is set to true).

# Arguments

**role** (_Required_, default="member", `text`)
> The role the user should have in the course. The options are `member` and `assignee`.

**groupId** (_Optional_, `integer`)
> If this is a learning event, it will require a `groupId`.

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
		"userId": 1,
		"courseId": 1,
		"learningNetworkId": 1,
		"learningNetworkCourseId": 1,
		"role": "member",
		"groupId": 2
	}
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
curl_setopt($request, CURLOPT_POST, 1);
curl_setopt($request, CURLOPT_POSTFIELDS, array('role' => 'member'));
curl_setopt($request, CURLOPT_TIMEOUT, 5);
curl_setopt($request, CURLOPT_RETURNTRANSFER, true);

$jsonResponse = curl_exec($request);
$arrayResponse = json_decode($jsonResponse, true);

curl_close($request);
```

# Error Codes