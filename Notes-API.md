## Get an existing Note

### Request
```
POST /notes/get
Authorization: Bearer <your_access_token>
```

### Form Data

| Attribute | Description |
|-----------|-------------|
| `Token` | Need to provide the token which generated during the login |
| `id` | Need to provide id of that paticular note. |


### Response
There are 3 types of responses.
| Status Code | Description |
|-------------|-------------|
| 200 | success, Notes related to that id will be displayed. |
| 403 | unauthorized user. |
| 400 | Bad Request Format or Not all attributes are available. |


#### Response Examples
##### 200 OK
```
{
    "id": "54",
    "title": "new",
    "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam id metus nunc. Curabitur placerat sem sit amet cursus imperdiet. Integer nec ex ut tellus lacinia dignissim sit amet vitae arcu. Proin at ante sed ligula rutrum condimentum condimentum volutpat elit. Sed feugiat dignissim est, at tincidunt risus vulputate at. Aliquam aliquam imperdiet libero, vel suscipit leo dignissim sed. Donec nec bibendum velit. Fusce pulvinar vehicula libero non ornare.\n\nEtiam malesuada condimentum nisl, at vehicula dui consectetur a. In rutrum mauris et justo sollicitudin, venenatis egestas magna blandit. Vivamus quis massa at dolor condimentum aliquet et ut elit. Nulla facilisi. Donec accumsan vestibulum sem ac hendrerit. Aenean laoreet diam quis mollis luctus. Duis ullamcorper, enim ut sollicitudin suscipit, dolor nisi convallis erat, vel congue dui dolor in elit. Vivamus suscipit ante vitae leo mollis hendrerit. Aenean dictum fermentum tellus porttitor molestie. Etiam tempus commodo est, id ornare lectus semper in. Sed malesuada felis sed viverra lacinia. Aenean aliquet semper egestas. Sed feugiat vulputate consequat. Donec volutpat, turpis non condimentum viverra, enim diam venenatis augue, in dictum tortor metus ut tortor. Nam ac nunc pharetra, lobortis nunc sit amet, accumsan dui. Mauris nec semper magna.\n\nPraesent nec bibendum nisl, id aliquam metus. Sed eget ornare lacus, ac mollis quam. Vivamus tristique ipsum id tortor tristique placerat quis nec neque. Integer vel ante sit amet massa porta tempus sed eget nibh. Aliquam tempor, sem sit amet pellentesque lobortis, lectus tortor venenatis libero, sit amet auctor neque urna id orci. Nulla tempor nulla id eros dignissim, et tempor sapien aliquam. Cras faucibus velit et tincidunt tristique. Quisque non nibh elit. ",
    "created_at": "12 minutes ago",
    "updated_at": "12 minutes ago"
}
```

##### 400 Bad Request
```
{
    "error": "Bad request"
}
```

## Edit an existing note
### Request

```
POST /auth/Edit
Authorization: Bearer <your_access_token>
```

#### Form Data

| Attribute | Description |
|-----------|-------------|
| `id` | Need of paticular NoteId |
| `title` | Need of paticular Note tittle |
| `body` | Need of paticular Note body |

### Response

There are 3 types of responses.

| Status Code | Description |
|-------------|-------------|
| 200 | User can modify the existing data. |
| 403 | unauthorized user. |
| 400 | Bad Request Format or Not all attributes are available |

#### Examples

##### 200 OK
```
{
    "id": "44",
    "title": "Edited node",
    "body": "This is edited body",
    "created_at": "1 day ago",
    "updated_at": "0 seconds ago"
}
```

##### 400 Bad Request

```
{
    "error": "Bad request"
}
```
## New Note

### Request

```
POST /auth/new
Authorization: Bearer <your_access_token>
```
#### Form Data

| Attribute | Description |
|-----------|-------------|
| `title` | Need of Note tittle |
| `body` | Need of Note body |
| `folder` | Need of existing folder |


### Response

There are 3 types of responses.

| Status Code | Description |
|-------------|-------------|
| 200 | User can create new note. |
| 403 | unauthorized user. |
| 400 | Bad Request Format . |

#### Response Examples

##### 200 OK

```
{
    "note_id": "56"
}
```

##### 400 Bad Request

```
{
    "error": "Bad request"
}
```

## Delete note

### Request

```
POST /auth/delete
Authorization: Bearer <your_access_token>
```

#### Form Data

| Attribute | Description |
|-----------|-------------|
| `Note id` | Need of paticular NoteId|
| `Token` | Need to provide the token generated during login |

### Response
There are 3 types of responses.

Status Code | Description
-- | --
200 | User can delete the existing data.
403 | unauthorized user.
400 | Bad Request Format .

#### Response Examples

##### 200 OK

```
{
    "message": "success"
}
```

##### 400 Bad Request

```
{
    "error": "Bad request"
}
```


