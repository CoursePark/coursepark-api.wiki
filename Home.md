* [[Introduction]]
* [[Calling the API]]
    * [[Code Examples]]
* [[Authentication]]
* [[Validation]]
* API Resources
    * Course ([[GET|Api-course-get]], [[POST|Api-course-post]], [[PUT|Api-course-put]], [[DELETE|Api-course-delete]])
        * Event([[GET|Api-course-event-get]])
            * Session([[GET|Api-course-event-session-get]])
        * Group ([[POST|Api-course-group-post]], [[PUT|Api-course-group-put]], [[DELETE|Api-course-group-delete]])
            * Event ([[POST|Api-course-group-event-post]], [[PUT|Api-course-group-event-put]])
    * Event ([[POST|Api-event-post]], [[PUT|Api-event-put]], [[DELETE|Api-event-delete]])
        * Location ([[GET|Api-event-location-get]], [[POST|Api-event-location-post]], [[PUT|Api-event-location-put]], [[DELETE|Api-event-location-delete]])
        * Session([[POST|Api-event-session-post]], [[PUT|Api-event-session-put]], [[DELETE|Api-event-session-delete]])
    * LearningNetwork ([[GET|Api-learningnetwork-get]], [[PUT|Api-learningnetwork-put]])
        * Course ([[GET|Api-learningnetwork-course-get]], [[POST|Api-learningnetwork-course-post]], [[DELETE|Api-learningnetwork-course-delete]], [[PUT|Api-learningnetwork-course-put]])
        * Descendant
            * Course ([[POST|Api-learningnetwork-descendant-course-post]], [[DELETE|Api-learningnetwork-descendant-course-delete]])
        * User ([[GET|Api-learningnetwork-user-get]], [[PUT|Api-learningnetwork-user-put]])
    * Certification([[GET|Api-certification-get]], [[PUT|Api-certification-put]])
        * Module([[POST|Api-certification-module-post]], [[DELETE|Api-certification-module-delete]])
    * Skill
        * Course ([[GET|Api-skill-course-get]])
    * User ([[GET|Api-user-get]], [[PUT|Api-user-put]])
        * Activity ([[GET|Api-user-activity-get]])
        * Course ([[GET|Api-user-course-get]])
            * Report ([[GET|Api-user-course-report-get]], [[POST|Api-user-course-report-post]], [[PUT|Api-user-course-report-put]])
        * LearningNetwork ([[GET|Api-user-learningnetwork-get]])
            * Course ([[POST|Api-user-learningnetwork-course-post]], [[DELETE|Api-user-learningnetwork-course-delete]])
                * Group ([[DELETE|Api-user-learningnetwork-course-group-delete]])
        * SingleSignOn ([[POST|Api-user-singlesignon-post]])
    * UserSingleSignOn ([[POST|Api-usersinglesignon-post]]) **DEPRECATED**