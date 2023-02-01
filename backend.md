# users
- `GET`     `/api/users` - returns all user information
- `POST`    `/api/users` - sign up
---
# session
- `GET`     `/api/session` - restore session
- `POST`    `/api/session` - login
- `DELETE`  `api/session` - logout
---
# servers
- `GET`     `/api/servers` - returns all servers
- `GET`     `/api/servers/:id` - returns server with matching id
- `POST`    `/api/servers` - create new server
- `PATCH`   `/api/servers/:id` - edit server
- `DELETE`  `/api/servers/:id` - delete server
---
# text_channels
- `POST`    `/api/text-channels` - create new text_channel
- `PATCH`   `/api/text-channels/:id` - edit text_channel
- `DELETE`  `/api/text-channels/:id` - delete text_channel
---
# voice_channels
- `POST`    `/api/voice-channels` - create new voice_channel
- `PATCH`   `/api/voice-channels/:id` - edit voice_channel
- `DELETE`  `/api/voice-channels/:id` - delete voice channel
---
# server_members
- `POST`    `/api/members` - add member to server
- `DELETE`  `/api/members/:id` - remove member from server
---
# messages
- `POST`    `/api/messages` - send message
- `PATCH`   `/api/messages/:id` - edit message
- `DELETE`  `/api/messages/:id` - delete message
---
# friendships
- `POST`    `/api/friendships` - send friend request
- `DELETE`  `/api/friendships/:id` - remove friend