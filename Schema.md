## users
| column name   | Data Type    | Details  |
| ------------- |:------------:| -----:   |
| id    | integer | not null, primary key |
| first_name    | string | not null |
| last_name    | string | not null |
| email    | string | not null |
| password_digest    | string | not null |
| session_token   | string | not null |
| primary_city    | string | not null |
| owner    | boolean | default: false |

## restaurants 
| column name   | Data Type    | Details  |
| ------------- |:------------:| -----:   |
| id    | integer | not null, primary key |
| owner_id| integer | not null |
| start_price | integer | not null |
| end_price | integer | not null |
| capacity | integer | not null |
| name | string | not null |
| address | string | not null |
| cusine_type | string | not null |
| phone_num | string | not null |
| website | string | not null |
| dining_style | string | not null |
| description | text | not null |
| open_time | time | not null |
| close_time | time | not null |


## reviews 
| column name   | Data Type    | Details  |
| ------------- |:------------:| -----:   |
| id    | integer | not null, primary key |
| author_id| integer | not null |
| restaurant_id| integer | not null |
| food | integer | not null |
| ambience | integer | not null |
| service | integer | not null |
| value | integer | not null |
| comment | text | not null |

## reservations
| column name   | Data Type    | Details  |
| ------------- |:------------:| -----:   |
| id    | integer | not null, primary key |
| customer_id| integer | not null |
| restaurant_id| integer | not null |
| num_ppl | integer | not null |
| book_time | time | not null |
| book_date | date | not null |



## favorites
| column name   | Data Type    | Details  |
| ------------- |:------------:| -----:   |
| id    | integer | not null, primary key |
| restaurant_id| integer | not null |
| customer_id| integer | not null |


