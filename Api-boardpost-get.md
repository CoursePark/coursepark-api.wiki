# Description

This method is for retrieving a single post or a list of the posts within a Learning Network

# Method & URL

`GET` `https://www.coursepark.com/api/board-post/1`

`GET` `https://www.coursepark.com/api/board-post?learningNetworkId=4`

`GET` `https://www.coursepark.com/api/board-post?learningNetworkId=4&include[]=comments&page=2&resultsPerPage=10&sort=priority&order=asc`

# Authentication

ACCESS_PUBLIC: a public method.

# Arguments

**id** (_Optional_, `id`)
> A post ID.

**learningNetworkId** (_Optional_, `integer`)
> The learning network id.

**userId** (_Optional_, `integer`)
> A post author user id to filter by.

**sticky** (_Optional_, `boolean`)
> A sticky status to filter by.

**priority** (_Optional_, `integer`)
> A priority to filter by.

**page** (_Optional_, default=1, `integer`)
> The requested page number.

**resultsPerPage** (_Optional_, default=10, max=100, `integer`)
> The number of results per page.

**sort** (_Optional_, default=created, `string`)
> Sort the results by either `created`, `modified`, `title` or `type`.

**order** (_Optional_, default=desc, `string`)
> Order the results in either `asc` or `desc` order.

**include** (_Optional_, default=null, `text`)
> To include additional info in the return, in an array or comma-separated-string format. Current options are `comments` and `tags`.

**avatarSize** (_Optional_, default=null, `integer`)
> If you want the user avatarSize paths returned, you will have to specify the desired size. Accepted sizes are `16`, `32`, `64`, `96`, `100`, `128`, `180`, `200` and `256`.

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
			"user": {
                              "id": 10003,
                              "firstname": "Mary",
                              "lastname": "Smithe",
                              "avatarFullPath": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=200&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F200.png&r=pg",
                        },
			"body": "Sample post",
			"created": "2011-08-08T11:00:00Z",
			"modified": "2011-08-09T11:00:00Z",
			"priority": 1,
			"sticky": true,
			"embed": {
				"id": 1,
				"type": "link",
				"description": "It's the most exciting release by Microsoft in years.",
				"providerName": "Techi",
				"providerUrl": "http://www.techi.com/",
				"thumbnailUrl": "http://cdn.techi.com/wp-content/uploads/2011/09/Windows-8-at-BUILD.jpg",
				"thumbnailWidth": 1089,
				"thumbnailHeight": 678,
				"width": 0,
				"height": 0,
				"url": "http://www.techi.com/2011/09/windows-8-at-build/"
			},
			"rating": 8,
			"numRatings": 25,
			"price": 9.99,
			"published": false,
			"thumbFullPath": "http://www.coursepark.com/uploads/images/courses/32/courseImage.jpg",
                        "comments": null,
			"tags": [
			    {
			        "id": 1,
			        "tag": "tag 1"
			    },
			    {
			        "id": 2,
			        "tag": "tag 2"
			    }
			]
		},
		{
			"id": 6,
			"user": {
                              "id": 10003,
                              "firstname": "Mary",
                              "lastname": "Smithe",
                              "avatarFullPath": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=200&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F200.png&r=pg"
                        },
			"body": "Sample post 6",
			"created": "2011-08-18T11:00:00Z",
			"modified": "2011-08-19T11:00:00Z",
			"priority": 1,
			"sticky": false,
			"embed": {},
			"tags": {},
                        "comments": [
                            {
			        "id": 2,
			        "body": "sample post comment 1",
			        "user": {
                                    "id": 10003,
                                    "firstname": "Mary",
                                    "lastname": "Smithe",
                                    "avatarFullPath": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=200&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F200.png&r=pg"
                                },
			        "created": "2011-10-18T11:00:00Z"
                            },
                            {
			        "id": 1,
			        "body": "sample post comment 2",
			        "user": {
                                    "id": 10003,
                                    "firstname": "Mary",
                                    "lastname": "Smithe",
                                    "avatarFullPath": "http://www.coursepark.localhttps://secure.gravatar.com/avatar/ab53a2911ddf9b4817ac01ddcd3d975f?s=200&d=https%3A%2F%2Fdev.coursepark.com%2Fimages%2Fstandards%2Fprofile%2F200.png&r=pg"
                                },
			        "created": "2011-09-18T11:00:00Z"
                            }
                        ]
		}
	]
}
```
# Error Codes