# Description

This method is for creating a course (includes quizzes and learning events).

# Method & URL

`POST` `https://secure.coursepark.com/api/course`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**sourceLearningNetworkId** (_Required_)
> The source Learning Network ID.

**title** (_Required_, `text`)
> The title for the given course.

**description** (_Required_, `text`)
> The description for the given course.

**type** (_Required_, default="online")
> The type of course this is.

**synopsis** (_Optional_, `text`)
> The synopsis for the given course.

**duration** (_Optional_, `text`)
> The duration for the given course.

**cost** (_Optional_, `decimal`)
> The cost of the given course. If left `null`, the course is considered free.

**language** (_Required_, default="en", `text`)
> Available options are `en` and `fr`.

**source** (_Required_, default="user_upload", `text`)
> The source for where the course is coming from.

# Example Response

# Error Codes