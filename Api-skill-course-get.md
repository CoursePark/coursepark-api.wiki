# Description

This method is for accessing course listings or an individual course depending on the provided filters.

# Method & URL

`GET` `https://secure.coursepark.com/api/skill/course?skills=skill1,skill2,skill3`

`GET` `https://secure.coursepark.com/api/skill/course?skills[]=skill1&skills[]=skill2&type=online&sortBy=weight&number=3`

# Authentication

**ACCESS_PUBLIC:** a public method.

# Arguments

**skills** (_Required_, `text`)
> A list of skills in a comma-separated or array format.

**type** (_Optional_, `text`)
> The type of course to be retrieved in a comma-separated or array format.  Options are `online`, `external`, `quiz`, `subscription` and `bundle`.

**sortBy** (_Optional_, default='title', `text`)
> Return set to be sorted by. Options are `title` and `weight`.

**limit** (_Optional_, default=10 min=1 max=100, `integer`)
> Number of return records.

# Example Response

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
			"id": 1,
			"title": "Test Individual Course 001",
			"description": "Test Individual Course Description 001",
			"type": "online",
			"synopsis": "Test Individual Course Synopsis",
			"duration": 3,
			"cost": 29.99,
			"language": {
				"shortname": "en",
				"name": "English"
			},
			"supportEmail": "support@coursepark.com",
			"creationStatus": 1,
			"source": "source1",
			"ceuTime": "1.5", 
			"searchable": 1,
			"weight": 2,
			"skills": [
				{
					"key": "good",
					"name": "DB.Skill.Good"
				},
				{
					"key": "well",
					"name": "DB.Skill.Well"
				},
				{
					"key": "excellent",
					"name": "DB.Skill.Excellent"
				}
			]
		}
	]
}
```

# Error Codes