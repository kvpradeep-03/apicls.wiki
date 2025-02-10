### Request prefix
```
https://apicls.selfmade.lol/api/
```
### Request
```
POST /auth/login
```
### Form Data
| Attribute | Description |
| -------- | ------- |
| `Username` | can be username or email address of the registered user |
| `Password` | password provided by the user |

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Login Ok, `token` should be retuned in response |
| 400 | Not all attributes are provided |
| 406 | Something is wrong check response for error message |

#### Examples
##### 200 Ok
```
{
    "message": "Login success",
    "token": "342a1a3479dd29f0086a511f759ce29c24042e363d88fa6230c10e2178d3f478"
}
```
##### 400 Bad Request
```
{
    "error": "Bad request"
}
```
##### 406 Conflict
```
{
    "error": "Password mismatch"
}
```
