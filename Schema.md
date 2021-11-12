# Postgres Database Schema
## Users
|column name    |data type|details                  |  
|---------------|---------|-------------------------|
|id             |integer  |not null, primary key    |  
|username       |string   |not null, indexed, unique|   
|email          |string   |not null, indexed, unique|  
|password_digest|string   |not null                 |  
|session_token  |string   |not null, indexed, unique|  
|created_at     |datetime |not null                 |  
|updated_at     |datetime |not null                 |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## Properties
|column name|data type|details                  |  
|-----------|---------|-------------------------|
|id         |integer  |not null, primary key    |  
|name       |string   |not null, indexed, unique|   
|address    |string   |not null, indexed, unique|   
|created_at |datetime |not null                 |  
|updated_at |datetime |not null                 |
* index on name, unique: true
* index on address, unique: true

## Likes
|column name|data type|details                       |  
|-----------|---------|------------------------------|
|id         |integer  |not null, primary key         |  
|user_id    |integer  |not null, indexed, foreign key|   
|prop_id    |integer  |not null, indexed, foreign key|   
|created_at |datetime |not null                      |  
|updated_at |datetime |not null                      |
* user_id references users
* prop_id references properties
* index on user_id, unique: true
* index on prop_id, unique: true
