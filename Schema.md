# Database Schema 

## Users
| column name | data type | details |
| ----------- | ----------| ------- |
| id | integer | not null, primary key|
| username | string | not null, indexed, unique| 
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null | 

* index on username, unique: true 
* index on email, unique: true 
* index on session_token, unique: true 

## Tracks
| column name | data type | details |
| ----------- | ----------| ------- |
| id | integer | not null, primary key|
| title | string | not null, indexed |
| lyrics | text | not null | 
| artist | string | not null |
| album | string | not null | 
| created_at | datetime | not null |
| updated_at | datetime | not null | 


* index on title

## Annotations 
| column name | data type | details |
| ----------- | ----------| ------- |
| id | integer | not null, primary key|
| text | text | not null |
| user_id | integer | not null, indexed |
| track_id | integer | not null, indexed |
| start | integer | not null |
| end | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null | 

* index on user_id 
* index on track_id

## Comments 
| column name | data type | details |
| ----------- | ----------| ------- |
| id | integer | not null, primary key|
| comment | text | not null |
| user_id | integer | not null, indexed |
| track_id | integer | indexed |
| annotation_id | integer | indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null | 

* index on user_id 
* index on track_id 
* index on annotation_id 

## Upvotes
| column name | data type | details |
| ----------- | ----------| ------- |
| id | integer | not null, primary key|
| user_id | integer | not null, indexed |
| comment_id | integer | indexed |
| annotation_id | integer | indexed| 
| created_at | datetime | not null |
| updated_at | datetime | not null | 

* index on user_id
* index on track_id 
* index on annotation_id 

