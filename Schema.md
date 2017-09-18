## users
| column name   | Data Type    | Details  |
| ------------- |:------------:| -----:   |
| id    | integer | not null, primary key |
| first_name    | string | not null |
| last_name    | string | not null |
| email    | string | not null |
| password_digest    | string | not null |
| session_token   | string | not null |
| primary_location    | string | not null |
| owner    | boolean | default: false |

## restaurants 
| column name   | Data Type    | Details  |
| ------------- |:------------:| -----:   |
| id    | integer | not null, primary key |
| owner_id| integer | not null |
| address | string | not null |
| open_time | time | not null |
| close_time | time | not null |
| cusine_type | string | not null |
| phone_num | integer | not null |
| website | string | not null |
| description | text | not null |
| dining_style | string | not null |
| price_range | integer | not null |

## reviews 
| column name   | Data Type    | Details  |
| ------------- |:------------:| -----:   |
| id    | integer | not null, primary key |
| author_id| integer | not null |
| restaurant_id| integer | not null |
| comment | text | not null |
| rating | integer | not null |

## reservations
| column name   | Data Type    | Details  |
| ------------- |:------------:| -----:   |
| id    | integer | not null, primary key |
| customer_id| integer | not null |
| restaurant_id| integer | not null |
| book_time | time | not null |
| book_date | date | not null |
| num_ppl | integer | not null |


## favorites
| column name   | Data Type    | Details  |
| ------------- |:------------:| -----:   |
| id    | integer | not null, primary key |
| restaurant_id| integer | not null |
| customer_id| integer | not null |


