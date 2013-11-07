# Description

This method is for updating a single user given an id.

# Method & URL

`PUT` `https://www.coursepark.com/api/user/:userId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires User or App authentication.

# Arguments

**firstname** (_Optional_, `text`)
> User's first name

**lastname** (_Optional_, `text`)
> User's last name

**profInterest** (_Optional_, `text`)
> User's professional interests

**persInterest** (_Optional_, `text`)
> User's personal interests

**jobTitle** (_Optional_, `text`)
> User's job title

**lpIndustry** (_Optional_, `text`)
> User's industry

**companyName** (_Optional_, `text`)
> User's company name

**skills** (_Optional_, `text`)
> User's skills

**learningInterests** (_Optional_, `text`)
> User's learning interests

**mentoringInterests** (_Optional_, `text`)
> User's mentoring interests

**location** (_Optional_, `text`)
> User's country

**eulaVersion** (_Optional_, `text`)
> User's last accepted version of the EULA

**timezone** (_Optional_, `text`)
> User's timezone id or name

**publicProfile** (_Optional_, `boolean`)
> Set user profile as public or private

**language** (_Optional_, `text`)
> Accept language id or language shortname

# Example Response

If you **DO NOT** have permission to update the given user:
```json
{
    "status": {
        "code": 403,
        "message": "Forbidden: You do not have access",
        "type": "failure",
        "details": null
    }
}
```

If you **DO** have permission to view additional details of the given user:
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
$request = curl_init('https://www.coursepark.com/api/user/1234'); // for userId 1234

$username = 'user@example.com'; // the user's email address
$password = 'example_password'; // the user's password

curl_setopt($request, CURLOPT_HTTPAUTH, CURLAUTH_BASIC);
curl_setopt($request, CURLOPT_USERPWD, $username . ':' . $password);
curl_setopt($request, CURLOPT_CUSTOMREQUEST, 'PUT');
curl_setopt($request, CURLOPT_POSTFIELDS, array('jobTitle' => 'My New Title', 'companyName' => 'Bluedrop'));
curl_setopt($request, CURLOPT_TIMEOUT, 5);
curl_setopt($request, CURLOPT_RETURNTRANSFER, true);

$jsonResponse = curl_exec($request);
$arrayResponse = json_decode($jsonResponse, true);

curl_close($request);
```

# Error Codes