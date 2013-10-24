# Description

This method is for accessing an event or a list of events within a course.

# Method & URL

`GET` `https://www.coursepark.com/api/course/event/:eventId`

`GET` `https://www.coursepark.com/api/course/:courseId/event`

`GET` `https://www.coursepark.com/api/course/:courseId/event?include=contacts,location,sessions`

# Authentication

**ACCESS_USER_REQUIRED:** Method requires a logged in user.

# Arguments

**courseId** (_Optional_, `integer`)
> A course ID.

**eventId** (_Optional_, `integer`)
> An event ID.

**include** (_Optional_, default=null, `text`)
> To include additional info in the return, in an array or comma-separated-string format. Options are `contacts`, `location` and `sessions`.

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
		"locationId": 2,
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
                "sessions": [
		    {
                        "id": 1,
		        "startDate": "2012-05-08T08:45:00Z",
		        "endDate": "2012-05-08T09:30:00Z",
		        "room": "room 1",
		        "deleted": false,
                        "instructor": [
	                    {
	                        "id": 1,
	                        "firstname": "event admin first name 1",
	                        "lastname": "event admin last name 1"
	                    }
                        ],
                    }
                    {
                        "id": 2,
		        "startDate": "2012-15-08T08:45:00Z",
		        "endDate": "2012-15-08T09:30:00Z",
		        "room": "room 1",
		        "deleted": false,
                        "instructor": null,
                    }
              ]
  	}
}
```

# Error Codes