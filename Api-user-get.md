# Description

This method is for accessing a single user given an id or email address. The information returned is based on the user's privacy settings and your permissions to see certain users.

# Method & URL

`GET` `https://secure.coursepark.com/api/user/:userId`

`GET` `https://secure.coursepark.com/api/user?email=user@example.com`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires User authentication or App authentication

# Arguments

**id** (_Optional_, `int`)
> Get a single user by id.

**email** (_Optional_, `text`)
> Get a user by their email address.

# Example Response

If you **DO NOT** have permission to view additional details of the given user:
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
			"id": 31,
			"email": "user@example.com",
			"firstname": "Tim",
			"lastname": "Cook",
			"profilepic": {
				"16": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=16&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F16.png&r=pg",
				"32": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=32&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F32.png&r=pg",
				"64": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=64&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F64.png&r=pg",
				"96": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=96&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F96.png&r=pg",
				"100": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=100&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F100.png&r=pg",
				"128": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=128&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F128.png&r=pg",
				"180": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=180&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F180.png&r=pg",
				"200": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=200&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F200.png&r=pg",
				"256": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=256&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F256.png&r=pg",
			}
		}
	]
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
	"data": [
		{
			"id": 31,
			"email": "user@example.com",
			"firstname": "Tim",
			"lastname": "Cook",
			"profilepic": {
				"16": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=16&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F16.png&r=pg",
				"32": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=32&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F32.png&r=pg",
				"64": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=64&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F64.png&r=pg",
				"96": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=96&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F96.png&r=pg",
				"100": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=100&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F100.png&r=pg",
				"128": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=128&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F128.png&r=pg",
				"180": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=180&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F180.png&r=pg",
				"200": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=200&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F200.png&r=pg",
				"256": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=256&d=https%3A%2F%2Fsecure.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F256.png&r=pg",
			},
			"profInterest": "Programming, Internets",
			"persInterest": "Snowboarding, Juggling",
			"profession": "Programmer",
			"jobTitle": "Release Engineer",
			"lpIndustry": "eLearning", 
			"companyName": "CoursePark",
			"skills": "Leading, Unit Testing",
			"learningInterests": "UI Design, Release Management, Leadership",
			"mentoringInterests": "Release Management",
			"numFollowers": 21,
			"numFollowing": 15,
			"bio": "I am a retiree taking a part time job in a Theme Park where it is required to have a WHMIS certificate. It is for this reason I am taking this added learning course.",
			"designations": "ACEC, NLACP",
			"societies": "ACMA",
			"awards": "5 Consecutive Years of Perfect Attendance at Stella Maris Academy",
			"address": {
				"country": {
					"code": "CA",
					"name": "Canada"
				}
			},
			"timezone": {
				"id": 1,
				"name": "America/St_Johns"
			}
		}
	]
}
```

# Error Codes