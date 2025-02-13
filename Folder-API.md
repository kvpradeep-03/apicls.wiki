## List all your folders

### Request
```
GET /folder/list
```

### Form Data
| Attribute | Description |
|-----------|-------------|
| `Token` | Need to provide the token which generated during the login |
##### Note: Need to provide token under authorization as Bearer token

### Response
There are 2 types of responses.
Status Code | Description
-- | --
200 | It will return the values as json data and list data one by one.
400 | Bad Request Format or The user is not authenticated.

#### Response Examples
##### 200 OK
```
{
    "id": "5",
    "name": "personal",
    "owner": "developer",
    "created_at": "2025-02-11 07:20:44",
    "created": "2 days ago",
    "count": "4"
},
{
    "id": "6",
    "name": "Office notes",
    "owner": "developer",
    "created_at": "2025-02-11 18:17:40",
    "created": "1 day ago",
    "count": "2"
}

```
##### 400 Bad Request
```
{
    "error": "Bad request"
}
```

## Create a new folder

### Request
```
  POST /folder/new
  Authorization: Bearer <your_access_token>
```

### Form Data
Attribute | Description
-- | --
Token | Need to provide the token which generated during the login
Name | Need to provide the name of the folder.

### Response
There are 3 types of responses.
Status Code | Description
-- | --
200 | Folder created successfully.
403 | unauthorized user.
400 | Bad Request Format or Not all attributes are available.

#### Response Examples
##### 200 OK
```
{
    "folder_id": "12"
}
```
##### 400 Bad Request
```
{
    "error": "Bad request"
}
```
## Get all notes

### Request
```
POST /folder/get_all_notes
Authorization: Bearer <your_access_token>
```
#### Form Data
| Attribute | Description |
|-----------|-------------|
| `Token` | Need to provide the token generated during login |

### Response
There are 3 types of responses.

| Status Code | Description |
|-------------|-------------|
| 200 | success it will list all the notes |
| 403 | unauthorized user. |
| 400 | Bad Request Format or Not all attributes are available. |

#### Response Examples

##### 200 OK
```
{
    "count": "2",
    "notes": [
        {
            "id": "48",
            "title": "developer",
            "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam id metus nunc. Curabitur placerat sem sit amet cursus imperdiet. Integer nec ex ut tellus lacinia dignissim sit amet vitae arcu. Proin at ante sed ligula rutrum condimentum condimentum volutpat elit. Sed feugiat dignissim est, at tincidunt risus vulputate at. Aliquam aliquam imperdiet libero, vel suscipit leo dignissim sed. Donec nec bibendum velit. Fusce pulvinar vehicula libero non ornare.\n\nEtiam malesuada condimentum nisl, at vehicula dui consectetur a. In rutrum mauris et justo sollicitudin, venenatis egestas magna blandit. Vivamus quis massa at dolor condimentum aliquet et ut elit. Nulla facilisi. Donec accumsan vestibulum sem ac hendrerit. Aenean laoreet diam quis mollis luctus. Duis ullamcorper, enim ut sollicitudin suscipit, dolor nisi convallis erat, vel congue dui dolor in elit. Vivamus suscipit ante vitae leo mollis hendrerit. Aenean dictum fermentum tellus porttitor molestie. Etiam tempus commodo est, id ornare lectus semper in. Sed malesuada felis sed viverra lacinia. Aenean aliquet semper egestas. Sed feugiat vulputate consequat. Donec volutpat, turpis non condimentum viverra, enim diam venenatis augue, in dictum tortor metus ut tortor. Nam ac nunc pharetra, lobortis nunc sit amet, accumsan dui. Mauris nec semper magna.\n\nPraesent nec bibendum nisl, id aliquam metus. Sed eget ornare lacus, ac mollis quam. Vivamus tristique ipsum id tortor tristique placerat quis nec neque. Integer vel ante sit amet massa porta tempus sed eget nibh. Aliquam tempor, sem sit amet pellentesque lobortis, lectus tortor venenatis libero, sit amet auctor neque urna id orci. Nulla tempor nulla id eros dignissim, et tempor sapien aliquam. Cras faucibus velit et tincidunt tristique. Quisque non nibh elit. ",
            "created_at": "2025-02-12 17:48:41",
            "updated_at": "2025-02-12 17:48:41",
            "owner": "developer",
            "folder_id": "5",
            "created": "18 hours ago",
            "updated": "18 hours ago"
        },
        {
            "id": "49",
            "title": "developer",
            "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam id metus nunc. Curabitur placerat sem sit amet cursus imperdiet. Integer nec ex ut tellus lacinia dignissim sit amet vitae arcu. Proin at ante sed ligula rutrum condimentum condimentum volutpat elit. Sed feugiat dignissim est, at tincidunt risus vulputate at. Aliquam aliquam imperdiet libero, vel suscipit leo dignissim sed. Donec nec bibendum velit. Fusce pulvinar vehicula libero non ornare.\n\nEtiam malesuada condimentum nisl, at vehicula dui consectetur a. In rutrum mauris et justo sollicitudin, venenatis egestas magna blandit. Vivamus quis massa at dolor condimentum aliquet et ut elit. Nulla facilisi. Donec accumsan vestibulum sem ac hendrerit. Aenean laoreet diam quis mollis luctus. Duis ullamcorper, enim ut sollicitudin suscipit, dolor nisi convallis erat, vel congue dui dolor in elit. Vivamus suscipit ante vitae leo mollis hendrerit. Aenean dictum fermentum tellus porttitor molestie. Etiam tempus commodo est, id ornare lectus semper in. Sed malesuada felis sed viverra lacinia. Aenean aliquet semper egestas. Sed feugiat vulputate consequat. Donec volutpat, turpis non condimentum viverra, enim diam venenatis augue, in dictum tortor metus ut tortor. Nam ac nunc pharetra, lobortis nunc sit amet, accumsan dui. Mauris nec semper magna.\n\nPraesent nec bibendum nisl, id aliquam metus. Sed eget ornare lacus, ac mollis quam. Vivamus tristique ipsum id tortor tristique placerat quis nec neque. Integer vel ante sit amet massa porta tempus sed eget nibh. Aliquam tempor, sem sit amet pellentesque lobortis, lectus tortor venenatis libero, sit amet auctor neque urna id orci. Nulla tempor nulla id eros dignissim, et tempor sapien aliquam. Cras faucibus velit et tincidunt tristique. Quisque non nibh elit. ",
            "created_at": "2025-02-12 17:58:52",
            "updated_at": "2025-02-12 17:58:52",
            "owner": "developer",
            "folder_id": "5",
            "created": "18 hours ago",
            "updated": "18 hours ago"
        },
        
    ]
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

### Form Data
| Attribute | Description |
|-----------|-------------|
| `Note_search_Term` | Need of particular folder Id (or) Title (or) Body |
| `Token` | Need to provide the token generated during login |

### Response
There are 3 types of responses.
| Status Code | Description |
|-------------|-------------|
| 200 | success data deleted. |
| 403 | unauthorized user. |
| 400 | Bad Request Format . |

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

## list

### Request
```
GET /folder/get
Authorization: Bearer <your_access_token>
```
#### Form Data

| Attribute | Description |
|-----------|-------------|
| `id` | need to provide the id of particular folder |
| `Token` | Need to provide the token generated during login |

### Response

There are 3 types of responses.

| Status Code | Description |
|-------------|-------------|
| 200 | User can modify the existing data. |
| 403 | unauthorized user. |
| 400 | Bad Request Format . |

#### Examples
##### 200 OK

#### Form Data

| Attribute | Description |
|-----------|-------------|
| `Token` | Need to provide the token which generated during the login |
| `Name` | Need to provide the name of the folder. |

