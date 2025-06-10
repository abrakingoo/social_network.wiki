### 🔌 WebSocket Connection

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
