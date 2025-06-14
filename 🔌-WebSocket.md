**Endpoint:**  
`GET /api/ws`

**Authentication:**  
Requires login (`session_id` cookie)

**Description:**  
Upgrades the HTTP connection to a WebSocket. This is used for real-time communication (e.g., live chat, notifications). The client must initiate a WebSocket handshake.

---

**Request:**  
Standard WebSocket upgrade request with appropriate headers.

**Response**

**Success:**  
Connection is successfully upgraded to a WebSocket. Communication continues over the WebSocket protocol.

**Error:**  
If the upgrade fails (e.g., missing headers, unauthorized):

```json
{
  "error": "failed to upgrade connection"
}
```
---

### 📡 WebSocket Message Protocol

Once connected to `/api/ws`, the server expects all communication to be sent as JSON-encoded messages with the following structure:

```json
{
  "type": "message_type",
  "data": {
    // payload specific to message_type
  }
}
````

The following message types are supported:

---

#### 🧍 `follow_request`

**Description:** Send a follow request to another user.

**Payload:**

```json
{
  "type": "follow_request",
  "data": {
    "recipient_Id": "string"
  }
}
```

---

#### ✅ `respond_follow_request`

**Description:** Accept or decline a follow request.

**Payload:**

```json
{
  "type": "respond_follow_request",
  "data": {
    "recipient_Id": "string",
    "status": "accepted" | "declined"
  }
}
```

---

#### 🚫 `unfollow`

**Description:** Unfollow a user.

**Payload:**

```json
{
  "type": "unfollow",
  "data": {
    "recipient_Id": "string"
  }
}
```

---

#### 🚪 `exit_group`

**Description:** Leave a group.

**Payload:**

```json
{
  "type": "exit_group",
  "data": {
    "group_id": "string"
  }
}
```

---

#### ✉️ `group_invitation`

**Description:** Invite a user to a group.

**Payload:**

```json
{
  "type": "group_invitation",
  "data": {
    "group_id": "string",
    "recipient_Id": "string"
  }
}
```

---

#### 📩 `respond_group_invitation`

**Description:** Accept or decline a group invitation.

**Payload:**

```json
{
  "type": "respond_group_invitation",
  "data": {
    "group_id": "string",
    "status": "accepted" | "declined"
  }
}
```

---

#### ➕ `group_join_request`

**Description:** Request to join a group.

**Payload:**

```json
{
  "type": "group_join_request",
  "data": {
    "group_id": "string"
  }
}
```

---

#### ☑️ `respond_group_join_request`

**Description:** Accept or decline a user's request to join a group.

**Payload:**

```json
{
  "type": "respond_group_join_request",
  "data": {
    "group_id": "string",
    "recipient_Id": "string",
    "status": "accepted" | "declined"
  }
}
```

---

### ❗ Error Response

If any message is invalid or fails to process, the server replies with an error message:

```json
{
  "type": "error",
  "message": "Descriptive error message"
}
```

```
```
