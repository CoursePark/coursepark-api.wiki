# Description

This method is for accessing an event or a list of events within a course.

# Method & URL

`GET` `https://www.coursepark.com/api/course/event/:eventId`

`GET` `https://www.coursepark.com/api/course/:courseId/event`

# Authentication

**ACCESS_USER_REQUIRED:** Method requires a logged in user.

# Arguments

**courseId** (_Optional_, `integer`)
> A course ID.

**eventId** (_Optional_, `integer`)
> An event ID.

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
		"id": 1,
		"name": "event name",
		"description": "event description",
		"numSeats": 5,
                "price": 19.95,
		"deleted": false,
                "course": [
		    {
                        "id": 2,
		        "title": "Whitter Hall",
		        "published": true
                    }
                ],
		"location": [
		    {
                        "id": 2,
		        "name": "Whitter Hall",
		        "room": "902",
		        "address1": "1230 Amsterdam Ave",
		        "address2": null,
		        "postal": "10027",
		        "city": "New York",
		        "deleted": false,
		        "country": [
	                    {
	                        "id": 39,
	                        "code": "CA",
	                        "name": "Canada"
	                    }
                        ],
		        "stateProvince": [
	                    {
	                        "id": 5,
	                        "code": "NL",
	                        "name": "Newfoundland and Labrador"
	                    }
                        ]
                    }
                ],
                "contacts": [
	            {
	                "id": 1,
	                "firstname": "event admin first name 1",
	                "lastname": "event admin last name 1"
	            }
	            {
	                "id": 2,
	                "firstname": "event admin first name 2",
	                "lastname": "event admin last name 2"
	            }
                ]
  	}
}
```

# Error Codes