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