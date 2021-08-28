# Frontend Routes 

| FE Route        | Backend API              |
| -----------     | -----------              |
| /signup         | POST /users              |
| /login          | GET /users               |
| /cars/new       | POST /cars               |  
| /cars           | GET /cars                |
| /cars/:id       | GET /cars/:id            |
|                 | DELETE /cars/:id         |
|                 | PUT /cars/:id            |
| /gas/new        | POST /gas                |  
| /gas            | GET /gas                 |
| /gas/:id        | GET /gas/:id             |
|                 | DELETE /gas/:id          |
|                 | PUT /gas/:id             |
| /trips/new      | POST /trips              |  
| /trips          | GET /trips               |
| /trips/:id      | GET /trips/:id           |
|                 | DELETE /trips/:id        |
|                 | POST /save/:car_id       |
|                 | DELETE /save/:car_id     | 
| /trips/:id/edit | UPDATE /trips/:id        |
| /save           | GET /save                | 
|                 | DELETE /save/:trip_id     |