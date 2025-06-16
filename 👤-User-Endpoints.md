### 👁️ Get Profile

**Endpoint:**  
`GET /api/profile`

**Authentication:**  
Requires login (`session_id` cookie)

**Description:**  
Returns a list of user profiles with personal information, post activity, and social connections.

**Response – Success:**
```json
[
  {
    "first_name": "string",
    "last_name": "string",
    "email": "string",
    "date_of_birth": "2023-01-01T00:00:00Z",
    "avatar": "string",
    "nickname": "string",
    "about_me": "string",
    "is_public": true,
    "created_at": "2023-01-01T00:00:00Z",
    "userposts": [/* array of Post objects */],
    "commentedpost": [/* array of Post objects */],
    "likedpost": [/* array of Post objects */],
    "likedcomments": [/* array of Post objects */],
    "followers": [
      {
        "id": "string",
        "firstname": "string",
        "lastname": "string",
        "nickname": "string",
        "avatar": "string"
      }
    ],
    "following": [
      {
        "id": "string",
        "firstname": "string",
        "lastname": "string",
        "nickname": "string",
        "avatar": "string"
      }
    ]
  }
]

```

**Response – Error:**
```json
{
  "error": "Descriptive error message"
}
```

---

### 🛠️ Update User Profile

**Endpoint:**  
`PATCH /api/updateUser`

**Content-Type:**  
`application/json`

**Authentication:**  
Requires login (`session_id` cookie) and CSRF protection (`X-CSRF-Token` header)

**Description:**  
Updates the profile details of the currently logged-in user. All fields are optional; only the fields provided in the request will be updated.

**Request Body (JSON):**

| Parameter      | Type      | Required | Description                          |
|----------------|-----------|----------|--------------------------------------|
| first_name     | string    | Optional | First name of the user               |
| last_name      | string    | Optional | Last name of the user                |
| email          | string    | Optional | New email address                    |
| date_of_birth  | datetime  | Optional | Date of birth in RFC3339 format      |
| nickname       | string    | Optional | Public nickname                      |
| about_me       | string    | Optional | Bio or description about the user    |
| is_public      | boolean   | Optional | Whether the profile is public        |

**Example Request:**

```json
{
  "first_name": "jay",
  "last_name": "jay",
  "email": "jay@gmail.com",
  "date_of_birth": "2002-01-01T00:00:00Z",
  "nickname": "jay jay",
  "about_me": "jay jay",
  "is_public": false
}
```

Response

Success:

```json
{
  "message": "User updated successfully"
}
```


Error:
```json
{
  "error": "Descriptive error message"
}
```
---

### 👥 Get All Users

**Endpoint:**  
`GET /api/users`

**CORS Support:**  
Also accepts `OPTIONS` request for CORS preflight.

**Authentication:**  
Requires login (session_id cookie)

---

**Description:**  
Retrieves a list of registered users with their profile information.

---

**Response:**

Success (200 OK):  
Returns an array of user objects:

```json
[
  {
    "id": "string",
    "email": "string",
    "password": "string",
    "confirmed_password": "string",
    "first_name": "string",
    "last_name": "string",
    "date_of_birth": "2023-01-01T00:00:00Z",
    "avatar": "string",
    "nickname": "string",
    "about_me": "string",
    "is_public": true,
    "created_at": "2023-01-01T00:00:00Z"
  }
]
```

**No Content (204):**
If no users are found:

```css
HTTP 204 No Content
```




