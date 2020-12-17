```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "jennychao42"
            }
        },
        boards: {
            2: {
                id: 2,
                boardName: "video team",
                authorId: 4,
                email: "user@user.com",
            },
            5: {
                id: 5,
                boardName: "audio engineering",
                authorId: 10,
                email: "tommyjones@gmail.com"
            },
            7: {
                id: 7,
                boardName: "social media strategy",
                authorId: 21,
                email: "kevin@gmail.com"
            }
        },
        lists: {
            4: {
                id: 4,
                title: "Agenda Items/Unassigned",
                boardId: 11,
                creatorId: 121
            },
            6: {
                id: 6,
                title: "Monthly To Dos",
                boardId: 21,
                creatorId: 42
            },
            21: {
                id: 21,
                title: "Backlog",
                boardId: 12,
                creatorId: 23
            }
        }
        cards: {
            5: {
                id: 5,
                name: "winter challenge",
                description: "come up with a list of things to accomplish before 2021",
                dueDate: "12/05/2020",
                listId: 33
            }
            10: {
                id: 10,
                name: "fix the tripod",
                description: "",
                dueDate: "12/02/2020",
                listId: 41
            }
            30: {
                id: 30,
                name: "wash your car",
                description: "with soap",
                dueDate: "",
                listId: 18
            }
        },
        comments: {
            7: {
                id: 7,
                body: "unable to get the part for the tripod. can we extend the daedline?",
                cardId: 1,
                creatorId: 55,
                email: "karly@gmail.com"
            }
            18: {
                id: 18,
                body: "suggestion for the winter challenge: archive old dvd collections",
                cardId: 22,
                creatorId: 15,
                email: "arny@gmail.com"
            }
        }
    }
    ui: {
        modal: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"]
    },
    session: { currentUserId: 15 }
}
```