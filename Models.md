var Projects = [
    {
        id: (number),
        idCounter: (counter),
        name: (string),
        description: (string),
        author: (string),
        startDate: (date),
        createDate: (date),
        modifiedDate: (date),
        milestones: [
            {
                name: (string),
                date: (date)
            }
        ],
        settings: {
            dayDuration: (number),
            weekend: [0,6],
            icon: (svg)
        },
        tasks: [
            {
                taskId: (id),
                projectId: (FK),
                name: (string),
                description: (string),
                estimateTime: (number),
                resource: (string),
                dependsOn: [
                    {
                        taskId: (number),
                        type: (string)
                    }
                ],
                attachments: [
                    {
                        attachmentId: (number),
                        fileName: (string),
                        mimetype: (string)
                    }
                ]
            }
        ]
    }
];

var FileAttachment = [
    {
        attachmentId: giud (FK),
        fileName: (name),
        relativePath: (string),
        mimetype: (string)
    }
];

var Users = [
    {
        userId: (number),
        firstname: (string),
        lastname: (string),
        email: (string),
        password: (string)
    }
];

var Ownerships = [
    {
        projectId: (FK),
        userId: (FK),
        role: (string)
    }
];

var Sessions = [
    {
        sessionToken: (number),
        userId: (FK)
    }
];