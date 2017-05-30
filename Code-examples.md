We have provided some basic examples of calling the CoursePark API using `PHP` below.

## PHP Code examples
### GET example - get a user by email address (optional)
```php
<?php
$email = 'myuser@website.com';
$request = curl_init('https://www.coursepark.com/api/GET/user?email=' . $email);

$username = '7608bff3edfbdd4be1598e5221beb425'; // can be your App Key or user email address
$password = '8d362cba7dc87dd2b576be5e28859dac'; // can by your App Secret or user password

curl_setopt($request, CURLOPT_HTTPAUTH, CURLAUTH_BASIC);
curl_setopt($request, CURLOPT_USERPWD, $username . ':' . $password);
curl_setopt($request, CURLOPT_TIMEOUT, 5);
curl_setopt($request, CURLOPT_RETURNTRANSFER, true);

$jsonResponse = curl_exec($request);
$arrayResponse = json_decode($jsonResponse, true);

curl_close($request);
```

### POST example - set a user's course status to Aborted
```php
<?php
$request = curl_init('https://www.coursepark.com/api/user/1234/course/5678/report');

$username = '7608bff3edfbdd4be1598e5221beb425'; // can be your App Key or user email address
$password = '8d362cba7dc87dd2b576be5e28859dac'; // can by your App Secret or user password

curl_setopt($request, CURLOPT_HTTPAUTH, CURLAUTH_BASIC);
curl_setopt($request, CURLOPT_USERPWD, $username . ':' . $password);
curl_setopt($request, CURLOPT_POST, 1);
curl_setopt($request, CURLOPT_POSTFIELDS, array('status' => 'Aborted'));
curl_setopt($request, CURLOPT_TIMEOUT, 5);
curl_setopt($request, CURLOPT_RETURNTRANSFER, true);

$jsonResponse = curl_exec($request);
$arrayResponse = json_decode($jsonResponse, true);

curl_close($request);
```

### PUT example - update the title and description of a course
```php
<?php
$request = curl_init('https://www.coursepark.com/api/course/1234');

$username = '7608bff3edfbdd4be1598e5221beb425'; // can be your App Key or user email address
$password = '8d362cba7dc87dd2b576be5e28859dac'; // can by your App Secret or user password

curl_setopt($request, CURLOPT_HTTPAUTH, CURLAUTH_BASIC);
curl_setopt($request, CURLOPT_USERPWD, $username . ':' . $password);
curl_setopt($request, CURLOPT_CUSTOMREQUEST, 'PUT');
curl_setopt($request, CURLOPT_POSTFIELDS, array('title' => 'My New Title', 'description' => 'My awesome new description'));
curl_setopt($request, CURLOPT_TIMEOUT, 5);
curl_setopt($request, CURLOPT_RETURNTRANSFER, true);

$jsonResponse = curl_exec($request);
$arrayResponse = json_decode($jsonResponse, true);

curl_close($request);
```

### DELETE example - deleting a course
```php
<?php
$request = curl_init('https://www.coursepark.com/api/course/1234');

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

### SSO example - Request a one time url that for log in
POST a request to get a one time url that can be passed to the user's client and when followed will automatically log in the user. It will create a new user with the provided firstname and lastname if a user with that email and interopId doesn't already exist. Forwards the user to the Learning Network as provided by the redirectUrl.
```php
<?php

$apiUrl = 'http://www.coursepark.com/api/1.1/user/single-sign-on';
$username = '7608bff3edfbdd4be1598e5221beb425'; // must be your App Key
$password = '8d362cba7dc87dd2b576be5e28859dac'; // must be your App Secret
$param = array(
    'email' => 'your_user@example.com',
    'interopId' => 'your_user_username',
    'learningNetworkId' => 24678,
    'source' => 'your_domain.com',
    'firstname' => 'User First',
    'lastname' => 'Last Name',
    'redirectUrl' => 'https://www.coursepark.com/learningnetwork/courses/index/id/24678',
);

$request = curl_init($apiUrl);
curl_setopt($request, CURLOPT_HTTPAUTH, CURLAUTH_BASIC);
curl_setopt($request, CURLOPT_USERPWD, $username . ':' . $password);
curl_setopt($request, CURLOPT_POST, 1);
curl_setopt($request, CURLOPT_POSTFIELDS, $param);
curl_setopt($request, CURLOPT_TIMEOUT, 5);
curl_setopt($request, CURLOPT_RETURNTRANSFER, true);

$jsonResponse = curl_exec($request);
curl_close($request);

$response = json_decode($jsonResponse);
error_log(json_encode($response, JSON_PRETTY_PRINT));
error_log($response->onetimeLoginUrl);
```