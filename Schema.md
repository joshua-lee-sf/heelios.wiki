# Schema

### ```Users```:
| Column Name | Data Type | Details|
|-------------| ----------|--------|
| ```id``` | bigint | not null, primary key|
| ```email```| string | not null, unique, indexed|
| ```session_token```| bigint | not null, indexed, unique|
|```password_digest```| bigint| not null|
|```full_name```| string | not null
|```created_at```| datetime | not null|
|```updated_at```| datetime| not null|

#### Associations:

### ```Cart```:
| Column Name | Data Type | Details|
|-------------| ----------|--------|
| ```id```| bigint| not null, primary key|
| ``` ``` | bigint | not null |

