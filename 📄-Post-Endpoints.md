### 📝 Add Post

**Endpoint:**  
`POST /api/addPosts`

**Content-Type:**  
`multipart/form-data`

**Authentication:**  
Requires login and CSRF protection (`session_id` + `X-CSRF-Token`)

**Description:**  
Creates a new post with optional media attachments. Multiple media files can be attached.

**Request Parameters (FormData):**

| Parameter | Type     | Required | Description                       |
|-----------|----------|----------|-----------------------------------|
| content   | string   | Yes      | Description text of the post      |
| media     | file[]   | Optional | One or more images/GIFs/videos    |

**Allowed Media MIME Types:**
- `image/jpeg`
- `image/png`
- `image/gif`
- `video/mp4`
- `video/quicktime`

**Response – Success:**
```json
{
  "message": "Post added successfully"
}
```

**Response – Error:**
```json
{
  "error": "Descriptive error message"
}
```

---

### 📥 Get Posts

**Endpoint:**  
`GET /api/getPosts`

**Authentication:**  
Requires login (`session_id` cookie)

**Description:**  
Retrieves a list of posts, including their content, media, comment threads, and interaction metrics (likes, dislikes, etc.).

**Response – Success:**
```json
[
  {
    "id": "string",
    "group_id": "string",
    "content": "string",
    "likes_count": 0,
    "dislikes_count": 0,
    "comments_count": 0,
    "comments": [
      {
        "id": "string",
        "post_id": "string",
        "user_id": "string",
        "group_id": "string",
        "content": "string",
        "media": [
          { "url": "string" }
        ],
        "likes_count": 0,
        "dislikes_count": 0,
        "created_at": "2023-01-01T00:00:00Z"
      }
    ],
    "media": [
      { "url": "string" }
    ],
    "privacy": "string",
    "created_at": "2023-01-01T00:00:00Z"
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