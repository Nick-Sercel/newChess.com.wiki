## `User`

| Column Name     | Data Type     | Details    |
| -------------   |:-------------:| -----:|
| `id`            | integer       | null: false, primary key |
| `username`      | string        | null: false |
| `email`         | string        | null: false, indexed: true, unique: true |
| `elo`           | integer       | null: false |

## `Friends`

| Column Name     | Data Type     | Details    |
| -------------   |:-------------:| -----:|
| `id`            | integer       | null: false, primary key |
| `user_id`       | integer       | null: false |
