
List rooms <br/>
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

