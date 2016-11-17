Project
* id: (number),
* name: (string),
* description: (string),
* author: (string),
* startDate: (date),
* createDate: (date),
* modifiedDate: (date),
* milestones: [
    {
        name: (string),
        date: (date)
    }
],
* settings: {
    dayDuration: (number),
    weekend: [0,6],
    icon: (.svg)
   }
+ calendar: (string)

Task
* projectId: (FK),
* name: (string),
* description: (string),
* estimateTime: (number),
* resource: (string),
* dependsOn: [
    { taskId: (number),
      type: (string)
    }
],
* attachments: [
    {
         attachmentId: (number),
         fileName: (string)
    }
],
+ optional progress: (number)

FileAttachment [
   {
       attachmentId: (FK),
       path: (string)
   }
]

User
* firstname: (string),
* lastname: (string),
* email: (string),
* password: (string)

Ownership
* projectId: (FK),
* userId: (FK),
* type: (string)

Sessions
* sessionId: (number),
* userId: (number)
