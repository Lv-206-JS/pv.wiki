# Project
* name (string)
* description (string)
* author (string)
* startDate (date)
* createDate (date)
* modifiedDate (date)
* milestones [
    {
        name, (string)
        date (date)
    }
]

# Task
* projectId (Foreign key)
* name (string)
* description (string)
* estimateTime (number - hours)
* resource (string)
* dependsOn []
* dependant []
* attachments [] (file)
+ optional progress (number - %)

# User
* firstname (string)
* lastname (string)
* email (string)
* password (string)
