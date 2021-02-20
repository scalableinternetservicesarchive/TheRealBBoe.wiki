The following endpoints cover how to list, view, create, and delete Members.

**To populate your table with test members:** <br/>
`docker-compose run web rake db:seed`

List members <br/>
**GET** `localhost:3000/members/`<br/>
Returns <br/>
```
[
    {
        "id": 1,
        "room_id": 1,
        "user_id": 1,
        "is_host": false,
        "created_at": "2021-02-19T01:54:16.478Z",
        "updated_at": "2021-02-19T01:54:16.478Z"
    },
    {
        "id": 2,
        "room_id": 1,
        "user_id": 2,
        "is_host": false,
        "created_at": "2021-02-19T01:54:16.507Z",
        "updated_at": "2021-02-19T01:54:16.507Z"
    }
]
```

Get a member <br/>
**GET** `localhost:3000/member/?id=3` <br/>
Returns
```
{
    "id": 3,
    "room_id": 1,
    "user_id": 1,
    "is_host": false,
    "created_at": "2021-02-19T01:54:16.478Z",
    "updated_at": "2021-02-19T01:54:16.478Z"
}
```

Create a member <br/>
**POST** `localhost:3000/member`<br/>
Request Body:
```
{
    "user_id": 1,
    "room_id": 1,
    "is_host": false
}
```
Returns (is_auth = true if password provided)
```
{
    "id": 4,
    "room_id": 1,
    "user_id": 1,
    "is_host": false,
    "created_at": "2021-02-19T05:30:28.205Z",
    "updated_at": "2021-02-19T05:30:28.205Z"
}
```

Delete a member <br/>
**DELETE** `localhost:3000/member/?id=2`<br/>
Returns (if id exists)
```
{
    "id": 2,
    "room_id": 1,
    "user_id": 2,
    "is_host": false,
    "created_at": "2021-02-19T01:54:16.507Z",
    "updated_at": "2021-02-19T01:54:16.507Z"
}
```
Returns (if id does not exist)
```
{
    "status": 404
}
```