The following endpoints cover how to list, view, and create Users.

**To populate your table with test users:** <br/>
`docker-compose run web rake db:seed`

List users <br/>
**GET** `localhost:3000/users/?room_id=1`<br/>
Returns (room_id is optional. no room_id will return all users.) <br/>
```
[
    {
        "id": 1,
        "is_auth": true,
        "username": "Ryan X.",
        "name": "Ryan",
        "password": "password",
        "created_at": "2021-02-18T08:18:25.843Z",
        "updated_at": "2021-02-18T08:18:25.843Z"
    },
    {
        "id": 2,
        "is_auth": true,
        "username": "aprilsanchez",
        "name": "April",
        "password": "password",
        "created_at": "2021-02-18T08:18:25.865Z",
        "updated_at": "2021-02-18T08:18:25.865Z"
    },
    {
        "id": 3,
        "is_auth": true,
        "username": "Laboni",
        "name": "Laboni",
        "password": "password",
        "created_at": "2021-02-18T08:18:25.872Z",
        "updated_at": "2021-02-18T08:18:25.872Z"
    }
]
```

Get a user <br/>
**GET** `localhost:3000/user/?id=3` <br/>
Returns
```
{
    "id": 3,
    "is_auth": true,
    "username": "Laboni",
    "name": "Laboni",
    "password": "password",
    "created_at": "2021-02-18T08:18:25.872Z",
    "updated_at": "2021-02-18T08:18:25.872Z"
}
```

Create a user <br/>
**POST** `localhost:3000/user`<br/>
Request Body:
```
{
    "username": "BBoe",
    "password": "password",
    "name": "Bryce"
}
```
Returns (is_auth = true if password provided)
```
{
    "id": 8,
    "is_auth": true,
    "username": "BBoe",
    "name": Bryce,
    "password": password,
    "created_at": "2021-02-18T08:47:00.809Z",
    "updated_at": "2021-02-18T08:47:00.809Z"
}
```

Delete a user <br/>
**DELETE** `localhost:3000/user/?id=3`<br/>
Returns (if id exists)
```
{
    "id": 3,
    "is_auth": true,
    "username": "Laboni",
    "name": "Laboni",
    "password": "password",
    "created_at": "2021-02-18T08:18:25.872Z",
    "updated_at": "2021-02-18T08:18:25.872Z"
}
```
Returns (if id does not exist)
```
{
    "status": 404
}
```