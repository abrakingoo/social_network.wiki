### ➕ Add Group

**Endpoint:**  
`POST /api/addGroup`

**Content-Type:**  
`application/json`

**Authentication:**  
Requires login (`session_id` cookie) and CSRF protection (`X-CSRF-Token` header)

**Description:**  
Creates a new user group with a title and optional description.

**Request Body (JSON):**

| Parameter   | Type   | Required | Description             |
|-------------|--------|----------|-------------------------|
| title       | string | Yes      | Name of the group       |
| description | string | Optional | Description of the group|

**Response – Success:**
```json
{
  "message": "Group created successfully"
}
```

**Response – Error:**
```json
{
  "error": "Descriptive error message"
}
```

### Get Group Data

**Endpoint:**  
`GET /api/getGroupData`

**Authentication:**  
Requires login (`session_id` cookie)

**Description:**  
Retrieves detailed information about a specific group, including metadata, posts, events, and members.

**Response**

**Success**  
Returns the group data in JSON format.

```json
{
  "id": "string",
  "title": "string",
  "about": "string",
  "Creator": {
    "id": "string",
    "firstname": "string",
    "lastname": "string",
    "nickname": "string",
    "avatar": "string"
  },
  "created_at": "2023-01-01T00:00:00Z",
  "group_post": [/* array of Post objects */],
  "members": [/* array of Creator objects */],
  "Events": [
    {
      "id": "string",
      "title": "string",
      "description": "string",
      "creator": {
        "id": "string",
        "firstname": "string",
        "lastname": "string",
        "nickname": "string",
        "avatar": "string"
      },
      "event_time": "2023-01-01T00:00:00Z",
      "created_at": "2023-01-01T00:00:00Z",
      "attendees": [/* array of Creator objects */]
    }
  ]
}

Error

{
  "error": "Descriptive error message"
}
