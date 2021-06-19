## `Users`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | not null, unique
`email` | string | not null, unique
`hashed_password` | string | not null
`created_at` | string | not null, default = CURRENT_TIMESTAMP