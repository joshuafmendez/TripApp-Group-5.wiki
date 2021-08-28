# PSQL Database Schema 

### users 
| Column Name | Datatype    | Constraints |
| ----------- | ----------- | ----------- |
| email       | VARCHAR(100)| unique      |
| pw_hash     | TEXT        | not null    |
| name        | VARCHAR(100)| not null    | 

### cars 
| Column Name   | Datatype    | Constraints        |
| -----------   | ----------- | -----------        |
| id            | INT         | unique             |
| make          | TEXT        | not null           |
| model         | TEXT        | not null           |
| year          | INT         | not null           |
| mileage       | INT         |                    |
| vin           | VARCHAR(55) | not null           |
| doors         | INT         |                    |
| transmission  | ENUM        | [manual, automatic]|

### gas
| Column Name   | Datatype    | Constraints         |
| -----------   | ----------- | -----------         |
| id            | INT         | not null            |
| car_id        | INT         | f_key: ref (cars.id)|
| gas_spent     | INT         | not null            |

### trips
| Column Name   | Datatype    | Constraints         |
| -----------   | ----------- | -----------         |
| id            | INT         | not null            |
| business_use  | BOOLEAN     | not null            |
| miles         | INT         | not null            |
| date          | INT         | not null            |
| reason        | TEXT        |                     |

### connected_tables
| Column Name   | Datatype    | Constraints          |
| -----------   | ----------- | -----------          |
| id            | INT         | not null             |
| gas_id        | INT         | f_key: ref (gas.id)  |
| car_id        | INT         | f_key: ref (cars.id) |
| trip_id       | INT         | f_key: ref (trip.id) |
| user_id       | INT         | f_key: ref (users.id)|

### save 
| Column Name | Datatype    | Constraints          |
| ----------- | ----------- | -----------          |
| trip_id     | INT         | f_key: ref (trip.id) |
| user_id     | INT         | f_key: ref (users.id)|