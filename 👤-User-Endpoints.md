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