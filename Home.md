* [[Introduction]]
* [[Calling the API]]
    * [[Code Examples]]
* [[Authentication]]
* [[Validation]]
* API Resources
    * BoardPost ([[GET|Api-boardpost-get]], [[DELETE|Api-boardpost-delete]])
        * Comment ([[POST|Api-boardpost-comment-post]], [[DELETE|Api-boardpost-comment-delete]])
    * Certification ([[GET|Api-certification-get]], [[PUT|Api-certification-put]])
        * Module ([[POST|Api-certification-module-post]], [[DELETE|Api-certification-module-delete]])
    * Course ([[GET|Api-course-get]], [[POST|Api-course-post]], [[PUT|Api-course-put]], [[DELETE|Api-course-delete]])
        * Event ([[GET|Api-course-event-get]], [[POST|Api-course-event-post]], [[PUT|Api-course-event-put]], [[DELETE|Api-course-event-delete]])
            * Session ([[GET|Api-course-event-session-get]], [[POST|Api-course-event-session-post]], [[PUT|Api-course-event-session-put]], [[DELETE|Api-course-event-session-delete]])
            * Location ([[GET|Api-course-event-location-get]], [[POST|Api-course-event-location-post]], [[DELETE|Api-course-event-location-delete]])
        * Group ([[POST|Api-course-group-post]], [[PUT|Api-course-group-put]], [[DELETE|Api-course-group-delete]])
            * Event ([[POST|Api-course-group-event-post]], [[PUT|Api-course-group-event-put]])
        * User
            * Feedback ([[GET|Api-course-user-feedback-get]], [[POST|Api-course-user-feedback-post]])
    * LearningNetwork ([[GET|Api-learningnetwork-get]], [[PUT|Api-learningnetwork-put]])
        * Course ([[GET|Api-learningnetwork-course-get]], [[POST|Api-learningnetwork-course-post]], [[DELETE|Api-learningnetwork-course-delete]], [[PUT|Api-learningnetwork-course-put]])
        * Descendant
            * Course ([[POST|Api-learningnetwork-descendant-course-post]], [[DELETE|Api-learningnetwork-descendant-course-delete]])
        * Report ([[GET|Api-learningnetwork-report-get]])
        * User ([[GET|Api-learningnetwork-user-get]], [[PUT|Api-learningnetwork-user-put]], [[DELETE|Api-learningnetwork-user-delete]])
    * Skill
        * Course ([[GET|Api-skill-course-get]])
    * User ([[GET|Api-user-get]], [[POST|Api-user-post]], [[PUT|Api-user-put]])
        * Activity ([[GET|Api-user-activity-get]])
        * Course ([[GET|Api-user-course-get]])
            * Report ([[GET|Api-user-course-report-get]], [[POST|Api-user-course-report-post]], [[PUT|Api-user-course-report-put]])
        * Email ([[PUT|Api-user-email-put]], [[DELETE|Api-user-email-delete]]) 
            * Activate ([[POST|Api-user-email-activate-post]])
        * Follower ([[GET|Api-user-follower-get]], [[POST|Api-user-follower-post]], [[DELETE|Api-user-follower-delete]])  
        * ForgotPassword ([[POST|Api-user-forgotpassword-post]])  
        * LearningNetwork ([[GET|Api-user-learningnetwork-get]])
            * Course ([[POST|Api-user-learningnetwork-course-post]], [[DELETE|Api-user-learningnetwork-course-delete]])
                * Group ([[DELETE|Api-user-learningnetwork-course-group-delete]])
        * Login ([[GET|Api-user-login-get]], [[POST|Api-user-login-post]], [[DELETE|Api-user-login-delete]]) 
        * OtherLearning ([[GET|Api-user-otherlearning-get]], [[POST|Api-user-otherlearning-post]], [[PUT|Api-user-otherlearning-put]], [[DELETE|Api-user-otherlearning-delete]]) 
        * Notification ([[GET|Api-user-notification-get]], [[PUT|Api-user-notification-put]])
        * SingleSignOn ([[POST|Api-user-singlesignon-post]])
    * UserSingleSignOn ([[POST|Api-usersinglesignon-post]]) **DEPRECATED**