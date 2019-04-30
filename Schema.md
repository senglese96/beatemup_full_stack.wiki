`users`  
 
| column_name         | datatype | validations                        |  
|---------------------|----------|------------------------------------|  
| **username**        | string   | null: false, indexed, unique: true |  
| **password_digest** | string   | null: false                        |  
| **session_token**   | string   | null: false, indexed, unique: true |  
| **email**           | string   | null: false                        |  

`events`  

| column_name       | datatype | validations          |  
|-------------------|----------|----------------------|  
| **host_id**       | integer  | null: false, indexed |  
| **event_address** | string   | null: false          |  
| **details**       | string   | null: false          |  
| **title**         | string   | null: false          |  
| **date**          | date     | null: false          |  
| **group_id**      | integer  | indexed              |  

`attendances`

| column_name     | datatype | validations |
|-----------------|----------|-------------|
| **attendee_id** | integer  | null: false |
| **event_id**    | integer  | null: false |

`groups`

| column_name     | datatype | validations                        |
|-----------------|----------|------------------------------------|
| **category**   | string   | null: false                        |
| **description** | string   |                                    |
| **name**        | string   | null: false, unique: true, indexed |
| **location**    | string   |                                    |

`memberships`

| column_name   | datatype | validations |
|---------------|----------|-------------|
| **member_id** | integer  | null: false |
| **group_id**  | integer  | null: false |

`comments`

| column_name       | datatype | validations          |
|-------------------|----------|----------------------|
| **body**             | string   | null: false          |
| **event_id**          | integer  | null: false, indexed |
| **parent_comment_id** | integer  |                      |
| **author_id**         | integer  | null: false, indexed |