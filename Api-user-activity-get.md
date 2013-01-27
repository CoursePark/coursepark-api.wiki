# Description

This method is for accessing a given user's list of activities on CoursePark.

# Method & URL

`GET` `https://secure.coursepark.com/api/user/:userId/activity`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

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
                "date": "2012-08-29 09:14:40",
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
                "date": "2012-08-29 09:14:15",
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
                "date": "2012-06-20 13:53:57",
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
                "date": "2012-06-20 10:14:16",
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
                "date": "2012-06-01 10:42:54",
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
                "date": "2012-06-01 10:42:53",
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
                "date": "2012-05-07 08:47:42",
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
                "date": "2012-04-18 10:13:30",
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
                "date": "2012-04-18 10:10:27",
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
                "date": "2012-04-18 10:05:49",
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
                "date": "2012-04-05 15:14:47",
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
                "date": "2012-04-05 15:11:41",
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
                "date": "2012-04-05 11:29:46",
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
                "date": "2012-04-05 10:57:18",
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
                "date": "2012-04-05 10:56:05",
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
                "date": "2012-04-05 10:39:17",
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
                "date": "2012-04-05 10:38:46",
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
                "date": "2012-04-05 10:28:29",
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
                "date": "2012-04-02 08:45:57",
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
            "id": 46515,
            "phrase": "[[#user|%userName%]] has modified their rating for [[#course|%courseName%]].",
            "created": {
                "date": "2012-04-02 08:45:49",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "userId": "30250",
                "courseName": "How to Design a Logo using Adobe Illustrator -Tutorial",
                "courseId": "10990",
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
            "id": 46516,
            "phrase": "[[#user|%userName%]] has modified their rating for [[#course|%courseName%]].",
            "created": {
                "date": "2012-04-02 08:45:49",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "courseName": "How to Design a Logo using Adobe Illustrator -Tutorial",
                "courseId": "10990",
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
                "id": 770,
                "name": "CoursePark Graphic Design",
                "thumbFullPath": "http://coursepark.local/images/standards/trainingarea/32.png"
            }
        },
        {
            "id": 46513,
            "phrase": "[[#user|%userName%]] has modified their rating for [[#course|%courseName%]].",
            "created": {
                "date": "2012-04-02 08:45:48",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "courseId": "10990",
                "courseName": "How to Design a Logo using Adobe Illustrator -Tutorial",
                "userName": "Brad Purchase",
                "userId": "30250"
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
            "id": 46514,
            "phrase": "[[#user|%userName%]] has modified their rating for [[#course|%courseName%]].",
            "created": {
                "date": "2012-04-02 08:45:48",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "courseName": "How to Design a Logo using Adobe Illustrator -Tutorial",
                "courseId": "10990",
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
                "id": 770,
                "name": "CoursePark Graphic Design",
                "thumbFullPath": "http://coursepark.local/images/standards/trainingarea/32.png"
            }
        },
        {
            "id": 46512,
            "phrase": "[[#user|%userName%]] has rated the  course [[#course|%courseName%]].",
            "created": {
                "date": "2012-04-02 08:45:45",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "userId": "30250",
                "userName": "Brad Purchase",
                "courseId": "10990",
                "courseName": "How to Design a Logo using Adobe Illustrator -Tutorial"
            },
            "user": {
                "id": 30250,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://secure.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": 770,
                "name": "CoursePark Graphic Design",
                "thumbFullPath": "http://coursepark.local/images/standards/trainingarea/32.png"
            }
        },
        {
            "id": 46511,
            "phrase": "[[#user|%userName%]] has rated the  course [[#course|%courseName%]].",
            "created": {
                "date": "2012-04-02 08:45:45",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "userName": "Brad Purchase",
                "userId": "30250",
                "courseId": "10990",
                "courseName": "How to Design a Logo using Adobe Illustrator -Tutorial"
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
            "id": 46510,
            "phrase": "[[#user|%userName%]] launched the course [[#course|%courseName%]].",
            "created": {
                "date": "2012-04-02 08:44:02",
                "timezone_type": 3,
                "timezone": "Canada/Newfoundland"
            },
            "detail": {
                "userName": "Brad Purchase",
                "courseId": "10990",
                "courseName": "How to Design a Logo using Adobe Illustrator -Tutorial",
                "userId": "30250"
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
                "date": "2011-11-30 09:44:12",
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