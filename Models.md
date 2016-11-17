# Project
* id (number)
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
* settings {
    dayDuration (number),
    weekend [0,6],
    icon (.svg)
   }
]
(+) calendar "name" (string)

# Task
* projectId (Foreign key)
* name (string)
* description (string)
* estimateTime (number (people hours))
* resource (string)
* dependsOn [
    { taskId,
      type
    }
]
* attachments [
    {
     attachmentId (number),
     fileName (string), 
    }
]
+ optional progress (number - %)

# FileAttachment [
   {
   attachmentId (FK),
   path (string)
   }
]

# User
* firstname (string)
* lastname (string)
* email (string)
* password (string)

# Ownership
* projectId (FK)
* userId (FK)
* type: "owner/reader" (string)

# Sessions
* sessionId (number)
* userId (number)
