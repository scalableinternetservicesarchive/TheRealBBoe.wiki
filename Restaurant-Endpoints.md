The following endpoints cover how to list, view, and create Restaurants.

List restaurants <br/>
**GET** `localhost:3000/restaurants/?location_id=2`<br/>
Returns (location_id is optional) <br/>
```
[
    {
        "id": 3,
        "name": "In n Out",
        "location_id": 2,
        "created_at": "2021-02-20T07:25:57.364Z",
        "updated_at": "2021-02-20T07:25:57.364Z",
        "description": "good burgers"
    },
    {
        "id": 4,
        "name": "Burger King",
        "location_id": 2,
        "created_at": "2021-02-20T07:25:57.364Z",
        "updated_at": "2021-02-20T07:25:57.364Z",
        "description": "good burgers"
    }
]
```

Get a restaurant <br/>
**GET** `localhost:3000/restaurant/?id=1` <br/>
Returns
```
{
    "id": 1,
    "name": "Bob's burgers",
    "location_id": 1,
    "created_at": "2021-02-20T07:11:05.042Z",
    "updated_at": "2021-02-20T07:11:05.042Z",
    "description": "good food"
}
```

Create a restaurant <br/>
**POST** `localhost:3000/restaurant`<br/>
Request Body:
```
{
    "name": "In n Out",
    "location_id": 2,
    "description": "good food"
}
```
Returns
```
{
    "id": 3,
    "name": "In n Out",
    "location_id": 2,
    "created_at": "2021-02-20T07:25:57.364Z",
    "updated_at": "2021-02-20T07:25:57.364Z",
    "description": "good food"
}
```