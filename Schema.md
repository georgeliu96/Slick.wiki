## Schema


### `users`
|column name|data type|details| 
|:---------:|:-------:|-----|
|`id`|`integer`| not null, primary key|
|`username`|`string`|not null|
|`email`|`string`|not null, indexed, unique|
|`password_digest`|`string`|not null|
|`session_token`|`string`|not null, indexed, unique|
|`created_at`|`datetime`|not null|
|`updated_at`|`datetime`|not null|

* index on `email, unique: true`
* index on `session_token, unique: true`



### `workspaces`
|column name|data type|details| 
|:---------:|:-------:|-----|
|`id`|`integer`| not null, primary key|
|`name`|`string`|not null|
|`url`|`string`|not null, indexed, unique|
|`created_at`|`datetime`|not null|
|`updated_at`|`datetime`|not null|

* index on `url, unique: true`



### `channels`
|column name|data type|details| 
|:---------:|:-------:|-----|
|`id`|`integer`| not null, primary key|
|`name`|`string`|not null|
|`workspace_id`|`integer`|not null, indexed|
|`created_at`|`datetime`|not null|
|`updated_at`|`datetime`|not null|

* `workspace_id` references `workspaces`
* index on `workspace_id`



### `direct_messages` 
(*possibly can combine this table into channels under a boolean, `dm?`*)

|column name|data type|details| 
|:---------:|:-------:|-----|
|`id`|`integer`| not null, primary key|
|`name`|`string`|not null|
|`workspace_id`|`integer`|not null, indexed|
|`created_at`|`datetime`|not null|
|`updated_at`|`datetime`|not null|

* `workspace_id` references `workspaces`
* index on `workspace_id`



### `messages` 
(*`channel_id` makes me think combining DM and Channel tables is more plausible, not sure if it make sense to add another row for dm_id*)

|column name|data type|details| 
|:---------:|:-------:|-----|
|`id`|`integer`| not null, primary key|
|`body`|`string`|not null|
|`channel_id`|`integer`|not null, indexed| 
|`user_id`|`integer`|not null, indexed|
|`created_at`|`datetime`|not null|
|`updated_at`|`datetime`|not null|

* `channel_id` references `channels` 
* `user_id` references `users` 
* index on `channel_id` 
* index on `user_id` 




## Joins Tables


### `user_workspaces` 
|column name|data type|details| 
|:---------:|:-------:|-----|
|`id`|`integer`| not null, primary key|
|`user_id`|`integer`| not null, indexed| 
|`workspace_id`|`integer`| not null, indexed| 
|`created_at`|`datetime`|not null|
|`updated_at`|`datetime`|not null|

* `user_id` references `users` 
* `workspace_id` references `workspaces` 
* index on `[:user_id, :workspace_id], unique: true` 
* index on `user_id` 
* index on `workspace_id` 



### `user_dms` 
(*however, without another table, we won't be able to tell which users are in which dm's, not necessary for channels because all channels in a workspace will be available to all of the users*)

|column name|data type|details| 
|:---------:|:-------:|-----|
|`id`|`integer`| not null, primary key|
|`workspace_id`|`integer`|not null, index|
|`user_id`|`integer`| not null, indexed| 
|`dm_id`|`integer`| not null, indexed| 
|`created_at`|`datetime`|not null|
|`updated_at`|`datetime`|not null|

* `workspace_id` references `workspaces` (*need this to know which workspace this dm belongs to, maybe?*)
* `user_id` references `users` 
* `dm_id` references `direct_messages` 
* index on `workspace_id`
* index on `[:user_id, :dm_id], unique: true` 
* index on `user_id` 
* index on `dm_id` 