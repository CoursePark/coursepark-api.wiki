# Description

This method is for accessing a given user's list of activities on CoursePark.

# Method & URL

`GET` `https://secure.coursepark.com/api/user/:userId/activity`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user or App with authorization to user.

# Arguments

**thumbSize** (_Optional_, `integer`)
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
    "data": [
        {
            "id": 133267,
            "phrase": "[[#followerUser|%followerUserName%]] is now following [[#followingUser|%followingUserName%]].",
            "created": {
                "date": "2012-08-29T09:14:40Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "followerUserName": "Brad Purchase",
                "followingUserName": "April Rees",
                "followingUserId": "62497",
                "followerUserId": "30250"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": null,
                "name": null,
                "thumbFullPath": null
            }
        },
        {
            "id": 133266,
            "phrase": "[[#followerUser|%followerUserName%]] is now following [[#followingUser|%followingUserName%]].",
            "created": {
                "date": "2012-08-29T09:14:15Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "followingUserName": "Amanda Matchett",
                "followingUserId": "64615",
                "followerUserName": "Brad Purchase",
                "followerUserId": "30250"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": null,
                "name": null,
                "thumbFullPath": null
            }
        },
        {
            "id": 84594,
            "phrase": "[[#user|%userName%]] posted on [[#post|the Board]].",
            "created": {
                "date": "2012-06-20T13:53:57Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "learningNetworkName": "CakePHP Sample Learning Network",
                "learningNetworkId": "35",
                "postId": "634",
                "userId": "30250",
                "userName": "Brad Purchase"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": 35,
                "name": "CakePHP Sample Learning Network",
                "thumbFullPath": "http://coursepark.local/images/standards/trainingarea/32.png"
            }
        },
        {
            "id": 84329,
            "phrase": "[[#user|%userName%]] posted on [[#post|the Board]].",
            "created": {
                "date": "2012-06-20T10:14:16Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "learningNetworkName": "BlueDrop Corporate Learning",
                "learningNetworkId": "729",
                "postId": "629",
                "userId": "30250",
                "userName": "Brad Purchase"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": 729,
                "name": "BlueDrop Corporate Learning",
                "thumbFullPath": "http://coursepark.local/images/standards/trainingarea/32.png"
            }
        },
        {
            "id": 74987,
            "phrase": "[[#followerUser|%followerUserName%]] is now following [[#followingUser|%followingUserName%]].",
            "created": {
                "date": "2012-06-01T10:42:54Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "followerUserId": "30250",
                "followingUserId": "4601",
                "followingUserName": "Christopher Trudel",
                "followerUserName": "Brad Purchase"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": null,
                "name": null,
                "thumbFullPath": null
            }
        },
        {
            "id": 74986,
            "phrase": "[[#followerUser|%followerUserName%]] is no longer following [[#followingUser|%followingUserName%]].",
            "created": {
                "date": "2012-06-01T10:42:53Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "followerUserName": "Brad Purchase",
                "followingUserId": "4601",
                "followingUserName": "Christopher Trudel",
                "followerUserId": "30250"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": null,
                "name": null,
                "thumbFullPath": null
            }
        },
        {
            "id": 61838,
            "phrase": "[[#user|%userName%]] joined [[#learningNetwork|%learningNetworkName%]].",
            "created": {
                "date": "2012-05-07T08:47:42Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "userId": "30250",
                "learningNetworkId": "1047",
                "learningNetworkName": "SMART Technologies Learning Network",
                "userName": "Brad Purchase"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": 1047,
                "name": "SMART Technologies Learning Network",
                "thumbFullPath": "http://coursepark.local/images/standards/trainingarea/32.png"
            }
        },
        {
            "id": 53891,
            "phrase": "[[#user|%userName%]] changed their profile photo.",
            "created": {
                "date": "2012-04-18T10:13:30Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "userId": "30250",
                "userName": "Brad Purchase"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": null,
                "name": null,
                "thumbFullPath": null
            }
        },
        {
            "id": 53888,
            "phrase": "[[#user|%userName%]] changed their profile photo.",
            "created": {
                "date": "2012-04-18T10:10:27Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "userId": "30250",
                "userName": "Brad Purchase"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": null,
                "name": null,
                "thumbFullPath": null
            }
        },
        {
            "id": 53884,
            "phrase": "[[#user|%userName%]] changed their profile photo.",
            "created": {
                "date": "2012-04-18T10:05:49Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "userId": "30250",
                "userName": "Brad Purchase"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": null,
                "name": null,
                "thumbFullPath": null
            }
        },
        {
            "id": 47839,
            "phrase": "[[#user|%commenterUserName%]] commented on [[#post|%receivingUserName%'s post]].",
            "created": {
                "date": "2012-04-05T15:14:47Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "commenterUserName": "Brad Purchase",
                "learningNetworkId": "729",
                "commenterUserId": "30250",
                "postId": "452",
                "learningNetworkName": "BlueDrop Corporate Learning",
                "receivingUserName": "Jacqueline Steeves"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": 729,
                "name": "BlueDrop Corporate Learning",
                "thumbFullPath": "http://coursepark.local/images/standards/trainingarea/32.png"
            }
        },
        {
            "id": 47838,
            "phrase": "[[#user|%commenterUserName%]] commented on [[#post|%receivingUserName%'s post]].",
            "created": {
                "date": "2012-04-05T15:11:41Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "commenterUserName": "Brad Purchase",
                "learningNetworkId": "729",
                "commenterUserId": "30250",
                "postId": "459",
                "learningNetworkName": "BlueDrop Corporate Learning",
                "receivingUserName": "Bradley Yetman"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": 729,
                "name": "BlueDrop Corporate Learning",
                "thumbFullPath": "http://coursepark.local/images/standards/trainingarea/32.png"
            }
        },
        {
            "id": 47623,
            "phrase": "[[#user|%commenterUserName%]] commented on [[#post|%receivingUserName%'s post]].",
            "created": {
                "date": "2012-04-05T11:29:46Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "commenterUserName": "Brad Purchase",
                "learningNetworkId": "729",
                "commenterUserId": "30250",
                "postId": "450",
                "learningNetworkName": "BlueDrop Corporate Learning",
                "receivingUserName": "Lori Connors"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": 729,
                "name": "BlueDrop Corporate Learning",
                "thumbFullPath": "http://coursepark.local/images/standards/trainingarea/32.png"
            }
        },
        {
            "id": 47598,
            "phrase": "[[#followerUser|%followerUserName%]] is now following [[#followingUser|%followingUserName%]].",
            "created": {
                "date": "2012-04-05T10:57:18Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "followerUserId": "30250",
                "followingUserId": "29916",
                "followingUserName": "Chris Sharpe",
                "followerUserName": "Brad Purchase"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": null,
                "name": null,
                "thumbFullPath": null
            }
        },
        {
            "id": 47596,
            "phrase": "[[#followerUser|%followerUserName%]] is now following [[#followingUser|%followingUserName%]].",
            "created": {
                "date": "2012-04-05T10:56:05Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "followerUserId": "30250",
                "followingUserId": "30493",
                "followingUserName": "Chris Sharpe",
                "followerUserName": "Brad Purchase"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": null,
                "name": null,
                "thumbFullPath": null
            }
        },
        {
            "id": 47570,
            "phrase": "[[#user|%commenterUserName%]] commented on [[#post|%receivingUserName%'s post]].",
            "created": {
                "date": "2012-04-05T10:39:17Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "receivingUserName": "Bradley Yetman",
                "learningNetworkId": "729",
                "commenterUserId": "30250",
                "postId": "448",
                "learningNetworkName": "BlueDrop Corporate Learning",
                "commenterUserName": "Brad Purchase"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": 729,
                "name": "BlueDrop Corporate Learning",
                "thumbFullPath": "http://coursepark.local/images/standards/trainingarea/32.png"
            }
        },
        {
            "id": 47568,
            "phrase": "[[#user|%userName%]] joined [[#learningNetwork|%learningNetworkName%]].",
            "created": {
                "date": "2012-04-05T10:38:46Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "userName": "Brad Purchase",
                "learningNetworkId": "729",
                "learningNetworkName": "BlueDrop Corporate Learning",
                "userId": "30250"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": 729,
                "name": "BlueDrop Corporate Learning",
                "thumbFullPath": "http://coursepark.local/images/standards/trainingarea/32.png"
            }
        },
        {
            "id": 47549,
            "phrase": "[[#followerUser|%followerUserName%]] is now following [[#followingUser|%followingUserName%]].",
            "created": {
                "date": "2012-04-05T10:28:29Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "followerUserName": "Brad Purchase",
                "followingUserId": "4269",
                "followingUserName": "Bradley Yetman",
                "followerUserId": "30250"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": null,
                "name": null,
                "thumbFullPath": null
            }
        },
        {
            "id": 46517,
            "phrase": "[[#user|%userName%]] launched the course [[#course|%courseName%]].",
            "created": {
                "date": "2012-04-02T08:45:57Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "userId": "30250",
                "courseId": "10990",
                "courseName": "How to Design a Logo using Adobe Illustrator -Tutorial",
                "userName": "Brad Purchase"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": null,
                "name": null,
                "thumbFullPath": null
            }
        },
        {
            "id": 16140,
            "phrase": "[[#user|%userName%]] changed their <strong>Professional Summary</strong> on their Learning Profile.",
            "created": {
                "date": "2011-11-30T09:44:12Z",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "userId": "30250",
                "userName": "Brad Purchase"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": null,
                "name": null,
                "thumbFullPath": null
            }
        }
    ]
}
```

# Error Codes