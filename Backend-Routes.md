# Backend Routes Table 

| HTTP Method | Controller  | Action      | URL                |
| ----------- | ----------- | ----------- | -----------        |  
| POST        | Users       | CREATE      | /users             |
| GET         | Users       | SHOW        | /users/:id         |
| POST        | Trips       | CREATE      | /trips             |
| GET         | Trips       | INDEX       | /trips             |  
| GET         | Trips       | SHOW        | /trips/:id         |
| DELETE      | Trips       | DESTROY     | /trips/:id         |
| PUT         | Trips       | UPDATE      | /trips/:id         |
| POST        | Gas         | CREATE      | /gas               |
| GET         | Gas         | INDEX       | /gas               |  
| GET         | Gas         | SHOW        | /gas/:id           |
| DELETE      | Gas         | DESTROY     | /gas/:id           |
| PUT         | Gas         | UPDATE      | /gas/:id           |
| POST        | Save        | CREATE      | /save/:trip_id     |
| DELETE      | Save        | DESTROY     | /save/:trip_id     |  
| GET         | Save        | INDEX       | /save              |