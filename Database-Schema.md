# Users

***

| column name     | data type     | details                     |
| :-------------- |:--------------| :---------------------------|
| `id`            | integer       | not null, primary key       |
| `username`      | string        | not null, indexed, unique   |
| `email`         | string        | not null, indexed, unique   |
| `session_token` | string        | not null, indexed, unique   |
|`password_digest`| string        | not null                    |

* `username` is indexed and unique
* `email` is indexed and unique
* `session_token` is indexed and unique