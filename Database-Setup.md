# PSQL Database Schema 

### users 
| Column Name | Datatype    | Constraints |
| ----------- | ----------- | ----------- |
| email       | VARCHAR(100)| unique      |
| UID         | VARCHAR(100)| unique      |
| pw_hash     | TEXT        | not null    |
| name        | VARCHAR(100)| not null    | 

### cars 
| Column Name   | Datatype    | Constraints        |
| -----------   | ----------- | -----------        |
| id            | INT         | unique             |
| make          | TEXT        | not null           |
| model         | TEXT        |                    |
| year          | INT         |                    |
| odometer      | INT         |                    |
| vin           | VARCHAR(55) |                    |
| doors         | INT         |                    |
| transmission  | ENUM        | [manual, automatic]|

### gas
| Column Name   | Datatype    | Constraints         |
| -----------   | ----------- | -----------         |
| id            | INT         | unique              |
| business_use  | BOOLEAN     | not null            |
| car_id        | INT         | f_key: ref (cars.id)|
| gas_spent     | INT         | not null            |
| date          | INT         | not null            |

### receipts
| Column Name   | Datatype    | Constraints          |
| -----------   | ----------- | -----------          |
| id            | INT         | unique               |
| receipt_url   | TEXT        |                      |
| gas_id        | INT         | f_key: ref (gas.id) |

### trips
| Column Name    | Datatype    | Constraints         |
| -----------    | ----------- | -----------         |
| id             | INT         | not null            |
| business_use   | BOOLEAN     | not null            |
| car_id         | INT         | f_key: ref (cars.id)|
| miles          | INT         | not null            |
| date           | INT         | not null            |
| reason         | TEXT        |                     |
| start_odometer | INT         |                     |
| stop_odometer  | INT         |                     |
| favorite       | BOOLEAN     |                     |

### connected_tables
| Column Name   | Datatype    | Constraints          |
| -----------   | ----------- | -----------          |
| id            | INT         | unique               |
| user_id       | INT         | f_key: ref (user.id) |
| car_id        | INT         | f_key: ref (cars.id) |

***f_key = foreign key***