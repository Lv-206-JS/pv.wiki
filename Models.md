Projects
[
{
* id: (number),
* idCounter: (counter),
* name: (string),
* description: (string),
* author: (string),
* startDate: (date),
* createDate: (date),
* modifiedDate: (date),
* milestones: [ { name: (string), date: (date) } ],
* settings: { dayDuration: (number), weekend: [0,6], icon: (svg) }
* tasks: [{
* * taskId: (id),
* * projectId: (FK),
* * name: (string),
* * description: (string),
* * estimateTime: (number),
* * resource: (string),
* * dependsOn: [ { taskId: (number), type: (string) } ],
* * attachments: [ { attachmentId: (number), fileName: (string), mimetype: (string) } ]
}]
]
FileAttachments 
[ 
{ 
* attachmentId: (FK), 
* fileName: (name),
* relativePath: (string),
* mimetype: (string) 
} 
]

Users
[
{
* firstname: (string),
* lastname: (string),
* email: (string),
* password: (string)
}
]

Ownerships
[
{
* projectId: (FK),
* userId: (FK),
* role: (string)
}
]

Sessions
[
{
* sessionId: (number),
* userId: (number)
}
]