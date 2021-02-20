
get room <br/>
**GET** `localhost:3000/room/?token=ABCDE`<br/>
**GET** `localhost:3000/room/?id=1`<br/>
Returns <br/>
```
{
    "id": 1,
    "token": "ABCDE",
    "name": "Manzanita Floor 1 Decision",
    "created_at": "2021-02-18T18:54:15.737Z",
    "updated_at": "2021-02-18T18:54:15.737Z",
    "location_id": 1
}
```

create room <br/>
**POST** `localhost:3000/room`<br/>
Request Body:
```
{
    "room_name": "the room",
    "location_id": 1 
}
```
Returns
```
{
    "id": 6,
    "token": "d695f2fa",
    "name": "the room",
    "created_at": "2021-02-20T06:14:39.083Z",
    "updated_at": "2021-02-20T06:14:39.083Z",
    "location_id": 1
}
```
