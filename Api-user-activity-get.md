# Description

This method is for accessing a given user's most recent activity feed. It will include information about the activity happening in the user's LNs, people they are following and any activity the user themselves perform.

# Method & URL

`GET` `https://www.coursepark.com/api/user/:userId/activity`

`GET` `https://www.coursepark.com/api/user/:userId/activity?learningNetworkId=1&happenedSince=2013-01-25&page=2&resultsPerPage=10&sort=created&order=asc`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user or App with authorization to user.

# Arguments

**thumbSize** (_Optional_, `integer`)
> If you want the thumbnail paths returned, you will have to specify the desired size. Accepted sizes are `16`, `32`, `64`, `96`, `100`, `128`, `180`, `200` and `256`.

**learningNetworkId** (_Optional_, `integer`)
>  The learning network id associating with the activity

**happenedSince** (_Optional_, `text`)
>  The date/time that activities happened since

**page** (_Optional_, default=1, `integer`)
> The requested page number.

**resultsPerPage** (_Optional_, default=10, max=100, `integer`)
> The number of results per page.

**sort** (_Optional_, default=created, `string`)
> Sort the results by `created`.

**order** (_Optional_, default=desc, `string`)
> Order the results in either `asc` or `desc` order.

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
            "id": 10,
            "phrase": "[[#followerUser|%followerUserName%]] is now following [[#followingUser|%followingUserName%]].",
            "htmlPhrase": "<a class='usePopupMedium' href='https://www.coursepark.com/mycoursepark/mylearningprofile/index/userId/15'>Mary Smith</a> is now following <a class='usePopupMedium' href='https://www.coursepark.com/mycoursepark/mylearningprofile/index/userId/1'>John Smith</a>",
            "created": "2012-08-29T09:14:40Z",
            "detail": {
                "followerUserName": "Brad Purchase",
                "followingUserName": "April Riker",
                "followingUserId": "11",
                "followerUserId": "20"
            },
            "user": {
                "id": 11,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://www.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": null,
                "name": null,
                "thumbFullPath": null
            }
        },
        {
            "id": 15,
            "phrase": "[[#followerUser|%followerUserName%]] is now following [[#followingUser|%followingUserName%]].",
            "htmlPhrase": "<a class='usePopupMedium' href='https://www.coursepark.com/mycoursepark/mylearningprofile/index/userId/15'>Mary Smith</a> is now following <a class='usePopupMedium' href='https://www.coursepark.com/mycoursepark/mylearningprofile/index/userId/1'>John Smith</a>",
            "created": "2012-08-29T09:14:15Z",
            "detail": {
                "followingUserName": "Amanda William",
                "followingUserId": "20",
                "followerUserName": "Brad Purchase",
                "followerUserId": "11"
            },
            "user": {
                "id": 11,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://www.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": null,
                "name": null,
                "thumbFullPath": null
            }
        },
        {
            "id": 20,
            "phrase": "[[#user|%userName%]] posted on [[#post|the Board]].",
            "htmlPhrase": "<a class='usePopupMedium' href='http://www.coursepark.com/mycoursepark/mylearningprofile/index/userId/1'>MyFirst1 MyLast1</a> posted on <a class='' href='http://www.coursepark.com/learningnetwork/board/show/id/1/postId/1'>the Board</a>.",
            "created": "2012-06-20T13:53:57Z",
            "detail": {
                "learningNetworkName": "CakePHP Sample Learning Network",
                "learningNetworkId": "35",
                "postId": "634",
                "userId": "11",
                "userName": "Brad Purchase"
            },
            "user": {
                "id": 11,
                "firstname": "Brad",
                "lastname": "Purchase",
                "thumbFullPath": "https://secure.gravatar.com/avatar/fcbd5ae24102bd6dc2dae815fe9e6d90?s=32&d=https://www.coursepark.com/images/standards/profile/32.png&r=pg"
            },
            "learningNetwork": {
                "id": 35,
                "name": "CakePHP Sample Learning Network",
                "thumbFullPath": "https://coursepark.com/images/standards/trainingarea/32.png"
            }
        }
    ]
}
```

# Error Codes