# Firestore Database Schema

## Collections

---

### `users/{uid}`
```json
{
  "uid": "firebase_auth_uid",
  "name": "Jane Smith",
  "email": "jane@company.com",
  "role": "user",              // "user" | "admin"
  "avatar": "https://...",     // URL to avatar image
  "createdAt": "Timestamp",
  "updatedAt": "Timestamp"
}
```

---

### `tickets/{ticketId}`
```json
{
  "ticketId": "TKT-ABC12345",   // Human-readable unique ID
  "title": "Cannot connect to VPN",
  "description": "Full description of the issue...",
  "category": "Network",        // Hardware|Software|Network|Account & Access|Email|Security|Performance|Other
  "priority": "high",           // low|medium|high|critical
  "status": "open",             // open|in-progress|resolved|closed
  "userId": "firebase_uid",
  "userName": "Jane Smith",
  "userEmail": "jane@company.com",
  "assignedTo": "admin_uid",    // null if unassigned
  "assignedName": "John Admin",
  "attachments": [
    {
      "name": "screenshot.png",
      "url": "https://storage.googleapis.com/...",
      "type": "image/png",
      "size": 204800
    }
  ],
  "createdAt": "Timestamp",
  "updatedAt": "Timestamp",
  "resolvedAt": "Timestamp"     // null until resolved
}
```

#### Subcollection: `tickets/{ticketId}/messages/{messageId}`
```json
{
  "text": "Have you tried restarting your VPN client?",
  "senderId": "firebase_uid",
  "senderName": "John Admin",
  "senderRole": "admin",        // "user" | "admin"
  "isNote": false,              // true = internal note (admin only)
  "createdAt": "Timestamp"
}
```

---

### `notifications/{notifId}`
```json
{
  "userId": "firebase_uid",     // target user (or "admins" for broadcast)
  "ticketId": "firestore_doc_id",
  "ticketRef": "TKT-ABC12345",
  "type": "new_ticket",         // new_ticket|status_update|new_message|announcement
  "message": "Your ticket status changed to: resolved",
  "read": false,
  "createdAt": "Timestamp"
}
```

---

### `feedback/{feedbackId}`
```json
{
  "ticketId": "firestore_doc_id",
  "userId": "firebase_uid",
  "userName": "Jane Smith",
  "rating": 5,                  // 1-5
  "comment": "Great support, very fast!",
  "createdAt": "Timestamp"
}
```

---

### `kb_articles/{articleId}`
```json
{
  "title": "How to Reset Your Password",
  "summary": "Step-by-step guide for password reset",
  "content": "Full article content here...",
  "category": "Account & Access",
  "draft": false,
  "order": 1,
  "createdAt": "Timestamp",
  "updatedAt": "Timestamp"
}
```

---

### `categories/{categoryId}` (optional, for dynamic categories)
```json
{
  "name": "Network",
  "description": "Network connectivity and infrastructure issues",
  "icon": "wifi",
  "active": true,
  "order": 3
}
```

---

## Indexes Required

| Collection | Fields | Purpose |
|---|---|---|
| tickets | userId ASC, createdAt DESC | User's own tickets |
| tickets | status ASC, createdAt DESC | Filter by status |
| tickets | priority ASC, createdAt DESC | Filter by priority |
| notifications | userId ASC, createdAt DESC | User notifications |
| notifications | userId ASC, read ASC | Unread count |
| kb_articles | order ASC | Sorted articles |

> Deploy indexes: `firebase deploy --only firestore:indexes`
