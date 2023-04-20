# Postgres Database Schema

### ```users```:
| **column name** | **data type** | **details**|
|-------------| ----------|--------|
| ```id``` | bigint | not null, primary key|
| ```email```| string | not null, unique, indexed|
| ```session_token```| bigint | not null, indexed, unique|
|```password_digest```| bigint| not null|
|```created_at```| datetime | not null|
|```updated_at```| datetime| not null|

* index on ```username, unique: true```
* index on ```email, unique: true```
* index on ```session_token, unique: true```

* ```has_many cart_items```
* ```has_many address```
* ```has_many orders```
* ```has_many favorites```

### ```cart_items```:
| **column name**| **data type** | **details**|
|-------------| ----------|--------|
| ```id```| bigint| not null, primary key|
| ```product_id``` | bigint | not null, indexed, foreign key: product_table|
| ```user_id``` | bigint | not null, indexed, foreign key: user_table|
|```quantity```| integer| not null|

* indexed on ```product_id, foreign_key: true```
* indexed on ```user_id, foreign_key: true```
* ```belongs_to user```
* ```belongs_to product```

### ```address```:
| **column name**| **data type** | **details**|
|-------------| ----------|--------|
| ```id```| bigint| not null, primary key|
| ```user_id``` | bigint | not null, indexed, foreign key: users_table |
| ```first_name``` | string | not null |
| ```last_name``` | string | not null |
|```street_address```| string |not null|
|```apt_suite```| string| |
|```city```| string | not null |
|```zip_code```| integer | not null|
|```country```| string | not null|
|```state```| string | not null|
|```phone_number```| integer | not null|

* indexed on ```user_id, foreign_key: true```
* ```belongs_to user```

### ```products```
| **column name**| **data type** | **details**|
|-------------| ----------|--------|
|```id```| bigint| not null, primary key|
|```product_name```| string | not null|
|```product_type```| string | not null|
|```product_size```| string | not null|
|```product_description```| text | not null|
|```product_price```| float | not null |
|```product_color```| string | |

* ```has_many favorites```
* ```has_many reviews```

### ```reviews ```
| **column name**| **data type** | **details**|
|-------------| ----------|--------|
|```id ```| bigint | not null, primary key |
|```reviewer_id```| bigint | not null, foreign key: users_table|
| ```product_id```| bigint | not null, foreign key: products_table|
|```title``` | string | not null|
|```rating```| integer |not null, maximum value|
|```review```| text | |

* ```belongs_to product```
* ```belongs_to reviewer```


### ```favorites```
| **column name**| **data type** | **details**|
|-------------| ----------|--------|
| ```id ```| bigint | not null, primary key |
| ```product_id```| bigint | not null, foreign key: products_table|
| ```favoritor_id```| bigint| not null, foreign key: users_table|

* ```belongs_to favoritor```
* ```belongs_to product```

### ```orders```
| **column name**| **data type** | **details**|
|-------------| ----------|--------|
| ```id ```| bigint | not null, primary key |
| ```buyer_id```| bigint | not null, foreign_key: users_table|
|```address_id```|bigint | not null, foreign_key: addresses_table|

* ```belongs_to buyer```
* ```belongs_to address```






