---

## Authentication Endpoints

### 🔐 Register

**Endpoint:**  
`POST /api/register`

**Content-Type:**  
`multipart/form-data`

**Description:**  
Registers a new user. The request must be sent as `FormData`.

**Request Parameters (FormData):**

| Parameter          | Type   | Required | Description                         |
|--------------------|--------|----------|-------------------------------------|
| first_name         | string | Yes      | First name of the user              |
| last_name          | string | Yes      | Second name of the user             |
| password           | string | Yes      | Password (min 8 chars)              |
| confirmed_password | string | Yes      | Same as password                    |
| email              | string | Yes      | Valid email address                 |
| date_of_birth      | string | Yes      | Date of birth (must be 13+ years)   |
| nickname           | string | Optional | An optional name                    |
| about              | string | Optional | A basic description                 |
| avatar             | file   | Optional | Optional picture/video for the user|

**Response – Success:**
```json
{
  "message": "User registered successfully"
}
```

**Response – Error:**
```json
{
  "error": "Descriptive error messages"
}
```

---

### 🔐 Login

**Endpoint:**  
`POST /api/login`

**Authentication:**  
Basic Auth (`Authorization: Basic <base64-encoded-email:password>`)

**Description:**  
Authenticates an existing user using Basic Auth credentials.

**Response – Success:**
```json
{
  "message": "Login successful"
}
```

**Cookies Set:**
- `session_id`: User's session ID  
- `csrf_token`: Token for CSRF protection

**Response – Error:**
```json
{
  "error": "descriptive error message"
}
```

---

### 🔐 Logout

**Endpoint:**  
`POST /api/logout`

**Authentication:**  
Requires login (`session_id` cookie)

**Description:**  
Logs out the current user by expiring the session cookie and removing the session from the database.

**Request Body:**  
_None_

**Response – Success:**  
Returns no content.  
**Status Code:** `204 No Content`

**Response – Error:**
```json
{
  "error": "Descriptive error message"
}
```

---

### 🔐 Security Notes

- After login, use the `csrf_token` cookie in the `X-CSRF-Token` header for all **state-changing** requests.
- The `session_id` cookie must be included in **all authenticated requests**.

---