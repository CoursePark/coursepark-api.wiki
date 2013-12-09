# Description

This method is to retrieve a certification.

# Method & URL

`GET` `https://www.coursepark.com/certification/10001`

`GET` `https://www.coursepark.com/certification/10001?include=modules&thumbSize=96`

`GET` `https://www.coursepark.com/certification/10001?include[]=modules`

# Authentication

ACCESS_USER_REQUIRED: Method requires a logged in user.

# Arguments

**id** (_Required_, `integer`)
> The certification course id.

**include** (_Optional_, default=null, `text`)
> To include additional info in the return, in an array or comma-separated-string format. Currently, one option is `modules`.

**thumbSize** (_Optional_,`integer`)
> If you want the thumbnail paths returned, you will have to specify the desired size. Accepted sizes are `16`, `32`, `64`, `96`, `100`, `128`, `180`, `200` and `256`.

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
            "id": 10001,
            "title": "Certification Course Title 10001",
            "description": "Certification Course Description 1",
            "thumbFullPath": "http://www.coursepark.com/uploads/images/certification/32/courseImage.jpg",
            "published": true,
            "price": 9.99,
	    "expiryEntrance": "2012-11-21T12:30:28Z",
	    "expiryExit": "2013-11-21T12:30:28Z",
	    "lockstep": true,
            "modules": [
                {
                    "id": 30001,
                    "name": "Certification Module A",
                    "description": "Certification Module A Desc",
                }
                {
                    "id": 30002,
                    "name": "Certification Module B",
                    "description": "Certification Module B Desc",
                    "topics" : [ 
                        {
		            "id": 1,
		            "name": "topic title 1",
		            "courses" : [
	                        {
		                    "id": 111,
		                    "title": "course title 111",
	                        }
	                        {
		                    "id": 222,
		                    "title": "course title 222",
	                        }
                           ]
                        }
                        {
		            "id": 2,
		            "name": "topic title 2",
		            "courses" : [
	                        {
		                    "id": 333,
		                    "title": "course title 333",
	                        }
	                    ]
                        }
                   ]
                }
            ]
        }
}
```

# Error Codes