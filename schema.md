# Schema
## `users`
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`            | bigint    | not null, primary key     |
| `username`      | string    | not null, unique, indexed |
|`password_digest`| string    | not null                  |
| `session_token` | string    | not null, unique, indexed |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |

- index on `username`, unique: true
- index on `session_token`, unique: true
- `has_many servers`
- `has_many friends`
- `has_many messages`
- `has_many owned_servers`


## `servers`
| Column Name  | Data Type | Details                       |
|--------------|-----------|-------------------------------|
| `id`         | bigint    | not null, primary key         |
| `server_name`| string    | not null                      |
| `owner_id`   | bigint    | not null, indexed, foreign key|
| `created_at` | datetime  | not null                      |
| `updated_at` | datetime  | not null                      |

- `owner_id` references `users`
- `belongs_to owner`
- `has_many members`
- `has_many voice_channels`
- `has_many text_channels`
- `has_many messages`


## `text_channels`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id`        | bigint    | not null, primary key          |
| `topic`     | string    | not null                       |
| `server_id` | bigint    | not null, indexed, foreign key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |

- `server_id` references `servers`
- `belongs_to server`
- `has_many messages`


## `voice_channels`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id`        | bigint    | not null, primary key          |
| `name`      | string    | not null                       |
| `server_id` | bigint    | not null, indexed, foreign key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |

- `server_id` references `servers`
- `belongs_to server`


## `server_members`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id`        | bigint    | not null, primary key          |
| `member_id` | bigint    | not null, indexed, foreign key |
| `server_id` | bigint    | not null, indexed, foreign key |
| `owner`     | boolean   | not null                       |

- `member_id` references `users`
- `server_id` references `servers`
- `belongs_to users`
- `belongs_to servers`


## `friendships`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id`        | bigint    | not null, primary key          |
| `user_id`   | bigint    | not null, indexed, foreign key |
| `friend_id` | bigint    | not null, indexed, foreign key |

- `user_id` references `users`
- `friend_id` references `users`
- `belongs_to users`


## `messages`
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id`        | bigint    | not null, primary key          |
| `text`      | text      | not null                       |
| `user_id`   | bigint    | not null, indexed, foreign key |
| `channel_id`| bigint    | not null, indexed, foreign key |
| `server_id` | bigint    | not null, indexed, foreign key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |

- `user_id` references `users`
- `channel_id` references `text_channels`
- `server_id` references `servers`
- `belongs_to user`
- `belongs_to channel`
- `belongs_to server`