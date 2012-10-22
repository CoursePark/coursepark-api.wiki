# Description

This method is for creating a course (includes quizzes and learning events).

# Method & URL

`POST` `https://secure.coursepark.com/api/course/{courseId}/group`

# Authentication

**ACCESS_LOGIN_REQUIRED:** Method requires a logged in user.

# Arguments

**name** (_Required_, `text`)
> The name for the new group.

**description** (_Required_, `text`)
> The text description for the new group.

**type** (_Required_, default="event",`text`)
> The type of event this is. Available options are `event`, `classroom_courses`, `webinars`, `conferences` and `other_courses`.

**numSeats** (_Optional_, `int`)
> The number of seats initially available for the event.

# Example Response

# Error Codes