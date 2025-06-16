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

#### ❌ `cancel_follow_request`

**Description:** Cancel a previously sent follow request.

**Payload:**

```json
{
  "type": "cancel_follow_request",
  "data": {
    "recipient_Id": "string"
  }
}
```

---

#### 💬 `private_message`

**Description:** Send a private message to another user.

**Payload:**

```json
{
  "type": "private_message",
  "data": {
    "recipient_Id": "string",
    "message": "string"
  }
}
```

---

#### 🗣️ `group_message`

**Description:** Send a message to a group.

**Payload:**

```json
{
  "type": "group_message",
  "data": {
    "group_id": "string",
    "message": "string"
  }
}
```

---

#### 📖 `read_notification`

**Description:** Mark a notification as read.

**Payload:**

```json
{
  "type": "read_notification",
  "data": {
    "notification_id": "string"
  }
}
```

---

#### 👀 `read_message`

**Description:** Mark a private message thread with a sender as read.

**Payload:**

```json
{
  "type": "read_message",
  "data": {
    "sender_id": "string"
  }
}
```

---

#### 🗙 `cancel_group_invitation`

**Description:** Cancel a group invitation previously sent to a user.

**Payload:**

```json
{
  "type": "cancel_group_invitation",
  "data": {
    "group_id": "string",
    "recipient_Id": "string"
  }
}
```

---

#### 🚫 `cancel_group_join_request`

**Description:** Cancel a previously sent group join request.

**Payload:**

```json
{
  "type": "cancel_group_join_request",
  "data": {
    "group_id": "string"
  }
}
```

---

### 📢 Server-Sent Notification Messages

#### 🧩 `notification` (Action-Based)

**Description:** Sent when a user-triggered action (like follow, join group, etc.) occurs that involves the recipient.

**Example Payload:**

```json
{
  "type": "notification",
  "case": "action_based",
  "action_type": "follow_request",
  "data": {
    // context-specific payload
  }
}
```

---

#### ℹ️ `notification` (Info-Based)

**Description:** Sent to inform a user of general updates, system messages, or statuses.

**Example Payload:**

```json
{
  "type": "notification",
  "case": "info_based",
  "data": {
    "info": {
      // details about the info
    }
  }
}
```

---

### ❗ Error Response

If a client message is invalid or processing fails, the server responds with:

```json
{
  "type": "error",
  "message": "Descriptive error message"
}
```

```
```
