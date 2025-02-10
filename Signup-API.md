### Request Prefix
```
https://apicls.selfmade.lol/api/
```

### Request
```
POST /auth/signup
```
### Form Data

| Attribute | Description |
| -------- | ------- |
| `Username` | Any username without space and must be alpha numeric. some symbols are allowed |
| `Email` | Email id of user to which verification is sent. Must be valid one |
| `Password` | Any password greater than 8 characters |

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Signup success and verification email sent |
| 400 | Bad request Format or Not all attributes are available |
| 409 | User already exist |

#### Example
##### 200 Ok
```
{
    "message": "Signup success",
    "userid": 10
}
```
##### 400 Bad Request
```
{
    "error": "Bad request"
}
```
##### 409 Conflict
```
{
    "error": "User already exists"
}
```