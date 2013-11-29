# Description

This method is for accessing a single user given an id or email address. The information returned is based on the user's privacy settings and your permissions to see certain users.

# Method & URL

`GET` `https://www.coursepark.com/api/user/:userId`

`GET` `https://www.coursepark.com/api/user?email=user@example.com&include[]=otherLearning`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires User authentication or App authentication

# Arguments

**email** (_Optional_, `text`)
> Get a user by their email address.

**singleResult** (_Optional_,  default=true, `boolean`)
> To return the first matched email result, instead of a set.

**include** (_Optional_, default=null, `text`)
> To include additional info in the return, in an array or comma-separated-string format. Currently options are `education` and `otherLearning`.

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
			"firstname": "Tim",
			"lastname": "Cook",
			"publicProfile": false,
                        "created": "2011-10-26T12:11:45Z",
			"profilepic": {
				"16": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=16&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F16.png&r=pg",
				"32": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=32&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F32.png&r=pg",
				"64": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=64&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F64.png&r=pg",
				"96": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=96&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F96.png&r=pg",
				"100": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=100&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F100.png&r=pg",
				"128": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=128&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F128.png&r=pg",
				"180": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=180&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F180.png&r=pg",
				"200": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=200&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F200.png&r=pg",
				"256": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=256&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F256.png&r=pg",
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
			"firstname": "Tim",
			"lastname": "Cook",
			"publicProfile": true,
			"created": "2011-10-26T12:11:45Z",
			"email": "user@example.com",
			"profilepic": {
				"16": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=16&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F16.png&r=pg",
				"32": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=32&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F32.png&r=pg",
				"64": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=64&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F64.png&r=pg",
				"96": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=96&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F96.png&r=pg",
				"100": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=100&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F100.png&r=pg",
				"128": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=128&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F128.png&r=pg",
				"180": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=180&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F180.png&r=pg",
				"200": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=200&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F200.png&r=pg",
				"256": "https://secure.gravatar.com/avatar/2e0d5407ce8609047b8255c50405d7b1?s=256&d=https%3A%2F%2Fwww.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F256.png&r=pg",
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
			"website": "www.myname.com",
			"designations": "ACEC, NLACP",
			"societies": "ACMA",
			"awards": "5 Consecutive Years of Perfect Attendance at Stella Maris Academy",
			"address": {
				"country": {
					"code": "CA",
					"name": "Canada"
				},
				"stateProvince": {
					"code": "NL",
					"name": "Newfoundland"
				},
                                "pcode": "A1A 2B2",
			},
			"timezone": {
				"id": 1,
				"name": "America/St_Johns",
			},
			"education" : [
                            {
				"id": 1,
				"institution": "Stella Maris Academy",
				"program": "B.Sc. Computer Science",
				"major": "CS",
				"minor": "Math",
				"year": 2001,
			    }
                            {
				"id": 2,
				"institution": "Bishop White",
				"program": "Graphic Printing Technology",
				"major": "Finance, Sociology",
				"minor": "Business",
				"year": 2002,
			    }
                        ],
			"otherLearning" : [
                            {
				"id": 1,
				"title": "Edmodocon12",
				"type": "E-Learning",
				"completed": "2012-06-01T00:00:00Z",
				"hours": 36.00,
				"organization": "P.I.E.C.E.S. Canada",
				"grade": "Pass",
				"notes": "Attended Ceric workshop ",
			    }
                        ]
		}
	]
}
```

# Error Codes