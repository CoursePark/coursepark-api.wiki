# Description

This method is for accessing course listings or an individual course. It is currently under development and is not available.

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**sourceLearningNetworkId** (Required)
The source Learning Network ID.

**title** (Required, `text`)
The title for the given course.

**description** (Required, `text`)
The description for the given course.

**type** (Required, default="online")
The type of course this is.

**synopsis** (Optional, `text`)
The synopsis for the given course.

**duration** (Optional, `text`)
The duration for the given course.

**cost** (Optional, `decimal`)
The cost of the given course. If left `null`, the course is considered free.

**language** (Required, default="en", `text`)
Available options are `en` and `fr`.

**source** (Required, default="user_upload", `text`)
The source for where the course is coming from.

# Example Response

# Error Codes