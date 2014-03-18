# Description

This method provides authorized third-party applications with single sign on.

# Method & URL

`POST` `https://www.coursepark.com/api/1.1/user/single-sign-on`

# Authentication

**ACCESS_APP_REQUIRED:** Method requires a registered App in CoursePark (key and secret).

# Arguments

**email** (_Required_, `text`)
> The email address for the user in CoursePark. If it doesn't already exist in CoursePark, it will be added.

**interopId** (_Required_, `text`)
> The unique identifying ID for the given user in the third-part application. Accepts either an integer or text value (such as GUIDs).

**firstname** (_Optional_, `text`)
> The first name for the given user. Required if user is not already in CoursePark.

**lastname** (_Optional_, `text`)
> The last name for the given user. Required if user is not already in CoursePark.

**learningNetworkId** (_Optional_, `text`)
> The learning network ID or a list of learning network IDs in a comma-separated or array format that the user will be added to during the single sign on process.

**learningNetworkIdentifier** (_Optional_, `text`)
> The learning network identifier or a list of learning network Identifiers in a comma-separated or array format that the user will be added to during the single sign on process.

**courseId** (_Optional_, `integer`)
> The Course ID that the user will be enrolled into during the single sign on process.

**source** (_Optional_, `text`)
> Simple text source that will describe how the user was initially created in CoursePark. This is only updated if the user doesn't already exist in CoursePark.

**redirectUrl** (_Optional_, `text`)
> The user will be redirected to this URL after the single-sign-on has completed. If authorization is required, they will first be directed to the authorization step and then after authorizing redirected to this URL.

**language** (_Optional_, default="en", `text`)
> Available languages are `en`, `fr`, `es`. If an invalid language is provided, the user will be set to `en`. We also accept variations of these language locales, such as `en_US`, `en_CA`, `fr_CA`, `es_AR`, etc.

# Example Responses

If the user has already authorized the provided App (or is a non-existing CP user), you will get a response with a `onetimeLoginUrl` that you should redirected the user to.
```json
{
	"status": {
		"code": 200,
		"message": "Ok",
		"type": "ok",
		"details": null
	},
	"data": {
		"userId": 1,
		"email": "newguy@example.com",
		"firstname": "Gary",
		"lastname": "Guy",
		"app": "b55cc41f98689f80fa6f87a3207b2689",
		"interopId": 1235,
		"status": "authorized",
		"onetimeLoginCode": "1a79a4d60de6718e8e5b326e338ae533",
		"onetimeLoginUrl": "https://www.coursepark.com/user/auth/login/onetimeLoginCode/1a79a4d60de6718e8e5b326e338ae533",
		"flagUserCreated": true,
		"flagUserActivated": true,
		"language": {
			"shortname": "en",
			"name": "English"
		}
	}
}
```

If an existing CP user and they have NOT authorized the provided App yet, the response will have an `authorizationUrl` that you should redirect the user to. The user will then be given an opportunity to authorize the provided App.
```json
{
	"status": {
		"code": 200,
		"message": "Ok",
		"type": "ok",
		"details": null
	},
	"data": {
		"userId": 2,
		"email": "existingguy@example.com",
		"app": "b55cc41f98689f80fa6f87a3207b2689",
		"interopId": 2225,
		"status": "none",
		"flagUserCreated": true,
		"flagUserActivated": true,
		"authorizationUrl": "https://www.coursepark.com/app/auth/request/key/b55cc41f98689f80fa6f87a3207b2689/email/existingguy%40example.com/interopId/2225/sig/e0801973336990ba6224b4daddf34360",
		"language": {
			"shortname": "fr",
			"name": "French"
		}
	}
}
```

# Example Code

```php
<?php
$request = curl_init('https://www.coursepark.com/api/1.1/user/single-sign-on');

$username = '7608bff3edfbdd4be1598e5221beb425'; // must be your App Key
$password = '8d362cba7dc87dd2b576be5e28859dac'; // must be your App Secret

curl_setopt($request, CURLOPT_HTTPAUTH, CURLAUTH_BASIC);
curl_setopt($request, CURLOPT_USERPWD, $username . ':' . $password);
curl_setopt($request, CURLOPT_POST, 1);
curl_setopt($request, CURLOPT_POSTFIELDS, array('email' => 'bradpurchase@gmail.com', 'interopId' => 1235));
curl_setopt($request, CURLOPT_TIMEOUT, 5);
curl_setopt($request, CURLOPT_RETURNTRANSFER, true);

$jsonResponse = curl_exec($request);
$arrayResponse = json_decode($jsonResponse, true);

curl_close($request);
```

# Error Codes