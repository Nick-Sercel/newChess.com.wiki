## `User`

| Column Name       | Data Type     | Details    |
| -------------     |:-------------:| -----:|
| `id`              | integer       | null: false, primary key |
| `username`        | string        | null: false |
| `email`           | string        | null: false, indexed: true, unique: true |
| `elo`             | integer       | null: false |
| `game_ids`        | string        | null: false |
| `session_token`   | string        | null: false |
| `password_digest` | string        | null: false |
| `created_at`      | datetime      | null: false |
| `updated_at`      | datetime      | null: false |

**note** - the game_ids column will contain a list of game id's separated by a space

## `Friends`

| Column Name       | Data Type     | Details    |
| -------------     |:-------------:| -----:|
| `id`              | integer       | null: false, primary key |
| `central_user_id` | integer       | null: false |
| `foreign_user_id` | integer       | null: false |
| `created_at`      | datetime      | null: false |
| `updated_at`      | datetime      | null: false |


## `Games`

| Column Name       | Data Type     | Details    |
| -------------     |:-------------:| -----:|
| `id`              | integer       | null: false, primary key |
| `central_user_id` | integer       | null: false |
| `foreign_user_id` | integer       | null: false |
| `winner_id`       | integer       | null: false |
| `moves_list`      | string        | null: false |
| `created_at`      | datetime      | null: false |
| `updated_at`      | datetime      | null: false |

**note** - the two user_id's here are for the two players of this particular game

## `Goals`

| Column Name       | Data Type     | Details    |
| -------------     |:-------------:| -----:|
| `id`              | integer       | null: false, primary key |
| `body`            | string        | null: false |
| `title`           | string        | null: false |
| `user_id`         | integer       | null: false |
| `created_at`      | datetime      | null: false |
| `updated_at`      | datetime      | null: false |