```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "jennychao42"
            },
            15: {
                id: 15,
                username: "tommyjones11"
            },
            22: {
                id: 22,
                username: "karapark03"
            }
        },
        boards: {
            2: {
                id: 2,
                boardName: "video team"
            }
            5: {
                id: 5,
                boardName: "audio engineering"
            }
            7: {
                id: 7,
                boardName: "social media strategy"
            }
        },
        lists: {
            4: {
                id: 4,
                title: "Agenda Items/Unassigned"
            },
            6: {
                id: 6,
                title: "Monthly To Dos"
            }
            21: {
                id: 21,
                title: "Backlog"
            }
        }
        cards: {
            5: {
                id: 5,
                cardTitle: "winter challenge",
                description: "come up with a list of things to accomplish before 2021",
                dueDate: "12/05/2020"
            }
            10: {
                id: 10,
                cardTitle: "fix the tripod",
                dueDate: "12/02/2020"
            }
            30: {
                id: 30,
                cardTitle: "wash your car"
            }
        },
        comments: {
            7: {
                id: 7,
                body: "unable to get the part for the tripod. can we extend the daedline?",
                authorId: 1
            }
            18: {
                id: 18,
                body: "suggestion for the winter challenge: archive old dvd collections",
                authorId: 22
            }
        }
    }
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"]
    },
    session: { currentUserId: 15 }
}
```