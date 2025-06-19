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
### 💌 Load Private Messages

**Client Message**

**Type:** `load_private_messages`  
**Description:**  
Requests the full history of private messages between the logged-in user and a specified recipient.

**Payload:**
```json
{
  "type": "load_private_messages",
  "data": {
    "recipient_Id": "string"
  }
}
````

---

**Server Response**

**Success:**
Returns an array of message objects between the current user and the specified recipient.

```json
{
  "type": "load_private_messages",
  "messages": [
    {
      "id": "9ceebb81-d090-4080-acd3-674d4587c6cd",
      "sender_id": "b5b099be-bc7c-4203-9c3b-6a7caf6c2d41",
      "receiver_id": "d12292f0-1e82-42a4-9440-a52dec5d248b",
      "content": "Hello",
      "is_read": true,
      "created_at": "2025-06-15T21:19:05Z"
    },
    {
      "id": "d9e5e129-c92c-4f23-b7fb-b5f82053caea",
      "sender_id": "b5b099be-bc7c-4203-9c3b-6a7caf6c2d41",
      "receiver_id": "d12292f0-1e82-42a4-9440-a52dec5d248b",
      "content": "Niaje msee",
      "is_read": true,
      "created_at": "2025-06-15T22:23:28Z"
    },
    {
      "id": "18d86f71-9b2a-48f3-9f52-7cb7aa64fbfd",
      "sender_id": "b5b099be-bc7c-4203-9c3b-6a7caf6c2d41",
      "receiver_id": "d12292f0-1e82-42a4-9440-a52dec5d248b",
      "content": "rada",
      "is_read": true,
      "created_at": "2025-06-15T22:23:37Z"
    }
  ]
}
```

---

**Error:**

If the message is malformed or validation fails, the server responds with:

```json
{
  "type": "error",
  "message": `descriptive error message`
}
```

**Notes:**

* The `recipient_Id` is required in the request.
* The `is_read` field indicates whether the message has been read by the recipient.

---
### 🗨️ Load Group Messages

**Client Message**

**Type:** `load_group_messages`  
**Description:**  
Requests the chat history for a specific group by providing its `group_id`.

---

**Payload:**
```json
{
  "type": "load_group_messages",
  "data": {
    "group_id": "string"
  }
}
````

---

**Server Response**

**Success:**
Returns an array of chat messages sent in the specified group.

```json
{
  "type": "load_group_messages",
  "messages": [
    {
      "id": "afa06f3d-e697-4d68-866b-cca3a6cd8d95",
      "group_id": "f146a57f-e3eb-435b-96a4-6dcc760b51d5",
      "sender_id": "b5b099be-bc7c-4203-9c3b-6a7caf6c2d41",
      "content": "Niaje",
      "created_at": "2025-06-19T17:57:00Z"
    }
  ]
}
```

---

**Error:**
If the request fails validation or an internal error occurs, the server returns:

```json
{
  "type": "error",
  "message": "Descriptive error message"
}
```

---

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
---