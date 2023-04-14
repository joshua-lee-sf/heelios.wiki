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
| ```session_token``` | bigint | not null, indexed |

### Associations:

### ```Addresses```:
| Column Name | Data Type | Details|
|-------------| ----------|--------|
| ```id```| bigint| not null, primary key|
| ``` user_id``` | bigint | not null |
| ``` first_name``` | string | not null |
| ``` last_name``` | string | not null |
|``` street_address```| string |not null|
|```apt_suite```| string| |
|```city```| string | not null |
|```zip_code```| integer | not null|
|```country/region```| string | not null|
|```state```| string | not null|
|```phone_number```| integer | not null|


### 

