# Description

This method is for updating a single user given an id.

# Method & URL

`PUT` `https://secure.coursepark.com/api/user/:userId`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires User authentication or App authentication

# Arguments

**profession** (_Optional_, `text`)
> User's profession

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

# Error Codes