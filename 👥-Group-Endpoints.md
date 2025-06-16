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
---

### 👥 Get Group Data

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
```

Error

```json
{
  "error": "Descriptive error message"
}
```
---

### 📅 Add Event

**Endpoint:**  
`POST /api/addEvent`

**Content-Type:**  
`application/json`

**Authentication:**  
Requires login (`session_id` cookie) and CSRF protection (`X-CSRF-Token` header)

**Description:**  
Creates a new event and associates it with a specified group.

**Request Body (JSON):**

| Parameter    | Type      | Required | Description                     |
|--------------|-----------|----------|---------------------------------|
| title        | string    | Yes      | Title of the event              |
| description  | string    | Yes      | Description of the event        |
| event_time   | time.Time | Yes      | Time when the event will occur  |
| group_title  | string    | Yes      | Title of the group to associate |
| location     | string    | Yes      | Place where event will occur    |

**Example Request:**

```json
{
  "title": "Weekly Meeting",
  "description": "Discuss project progress and blockers.",
  "event_time": "2025-06-10T15:00:00Z",
  "group_title": "Developers Hub"
}
```

Response

Success

```json
{
  "message": "event added successfully"
}
```

Error

```json
{
  "error": "Descriptive error message"
}
```
---
### 👥 Get All Groups

**Endpoint:**  
`GET /api/groups`

**Authentication:**  
Requires login (`session_id` cookie)

**Description:**  
Fetches a list of all available user groups with basic metadata, including whether the logged-in user has joined the group and their role in it.

**Response**

**Success:**  
Returns an array of group objects.

```json
[
  {
    "id": "string",
    "title": "string",
    "about": "string",
    "creator": {
      "id": "string",
      "first_name": "string",
      "last_name": "string",
      "nickname": "string",
      "avatar": "string"
    },
    "created_at": "2023-01-01T00:00:00Z",
    "members_count": 42,
    "is_joined": true,
    "user_role": "admin"
  }
]
```

Error:

```json
{
  "error": "Descriptive error message"
}
```
---
### 🗑️ Delete Group

**Endpoint:**  
`DELETE /api/deleteGroup`

**Authentication:**  
Requires login (`session_id` cookie) and CSRF protection (`X-CSRF-Token` header)

**Description:**  
Deletes an existing group by its title. Only authorized users (e.g., group creators or admins) can delete the group.

---

**Request Body (JSON)**

| Parameter   | Type   | Required | Description        |
|-------------|--------|----------|--------------------|
| `title`     | string | Yes      | Title of the group |

```json
{
  "title": "Book Lovers Club"
}
```

Response

Success:

```json
{
  "message": "Group deleted successfully"
}
```

Error:

```json
{
  "error": "Descriptive error message"
}
```
----

### 📅 RSVP to Event

**Endpoint:**  
`POST /api/rsvp`

**CORS Support:**  
Also accepts `OPTIONS` request for CORS preflight.

**Authentication:**  
Requires login (session_id cookie) and CSRF protection (X-CSRF-Token header)

**Content-Type:**  
`application/json`

---

**Description:**  
Submits an RSVP (attendance status) for an event.

---

**Request Body:**

```json
{
  "eventId": "string",   // ID of the event to RSVP to
  "status": "string"     // RSVP status (e.g., "going", "not_going")
}
````

---

**Response:**

 Success:

```json
{
  "message": "RSVP recorded successfully"
}
```

 Error:

```json
{
  "error": "Descriptive error message"
}
```

---

**Note:**
The `status` field should be one of the accepted RSVP states as defined by the backend i.e `going, not_going`.




