```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: zausa,
            },
            2: {
                id: 2,
                username: baus
            },
            3: {
                id: 3,
                username: zaus
            }

        },
        servers: {
            1: {
                id: 1,
                serverName: "zausa's haus",
                ownerId: 1
            },
            2:{
                id: 2,
                serverName: "baus haus",
                ownerId: 2
            },
            3: {
                id: 3,
                serverName: "zaus haus",
                ownerId: 3
            }
        },
        textChannels: {
            1: {
                id: 1,
                topic: 'general',
                serverId: 1
            },
            2: {
                id: 2,
                topic: 'TFT',
                serverId: 1
            },
            3: {
                id: 3,
                topic: 'general',
                serverId: 2
            }
        },
        voiceChannels: {
            1: {
                id: 1,
                name: "chillin'",
                serverId: 1
            },
            2: {
                id: 2,
                name: "gamin'",
                serverId: 1
            },
            3: {
                id: 3,
                name: "study-room",
                serverId: 1
            }
        },
        messages: {
            1: {
                id: 1,
                text: 'hello world',
                userId: 1,
                channelId: 1,
                serverId: 1
            },
            2: {
                id: 2,
                text: 'testing messages',
                userId: 2,
                channelId: 2,
                serverId: 2
            },
            3: {
                id: 3,
                text: 'this is my haus',
                userId: 3,
                channelId: 3,
                serverId: 3
            }
        },
        serverMembers: {
            1: {
                id: 1,
                memberId: 1,
                serverId: 1,
                owner: true
            },
            2: {
                id: 2,
                memberId: 2,
                serverId: 1,
                owner: false
            },
            3: {
                id: 3,
                memberId: 2,
                serverId: 2,
                owner: true
            }
        },
        usersFriends: {
            1: {
                id: 1,
                userId: 1,
                friendId: 2
            },
            2: {
                id: 2,
                userId: 2,
                friendId: 1
            },
            3: {
                id: 3,
                userId: 2,
                friendId: 3
            }
        }
    },
    errors: {
        login: ["Incorrect username or password"],
        serverName: ["Server must have name"],
        textChannelTopic: ["Channel must have a topic"],
        voiceChannelName: ["Channel must have a name"]
    },
    session: {currentUserId: 1}
}
```