# Schema

### ```Users```:
| **column name** | **data type** | **details**|
|-------------| ----------|--------|
| ```id``` | bigint | not null, primary key|
| ```email```| string | not null, unique, indexed|
| ```session_token```| bigint | not null, indexed, unique|
|```password_digest```| bigint| not null|
|```full_name```| string | not null
|```created_at```| datetime | not null|
|```updated_at```| datetime| not null|

* index on ```username, unique: true```
* index on ```email, unique: true```
* index on ```session_token, unique: true```

### ```Cart```:
| **column name**| **data type** | **details**|
|-------------| ----------|--------|
| ```id```| bigint| not null, primary key|
| ```session_token``` | bigint | not null, indexed|

#### Associations:

### ```Addresses```:
| **column name**| **data type** | **details**|
|-------------| ----------|--------|
| ```id```| bigint| not null, primary key|
| ``` user_id``` | bigint | not null, indexed, foreign key |
| ``` first_name``` | string | not null |
| ``` last_name``` | string | not null |
|``` street_address```| string |not null|
|```apt_suite```| string| |
|```city```| string | not null |
|```zip_code```| integer | not null|
|```country/region```| string | not null|
|```state```| string | not null|
|```phone_number```| integer | not null|

#### Associations

### 

