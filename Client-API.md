# Client API

The native client channel provides a local REST + WebSocket API for the built-in web UI and other desktop/local clients.

## CLI Commands

```bash
lele client pin
lele client pin --device "My Desktop"
lele client list
lele client pending
lele client remove <client_id>
lele client status
```

## Auth Flow

### 1. Generate a PIN

```bash
lele client pin --device "My Desktop"
```

REST:
```
GET /api/v1/auth/pin?device_name=My%20Desktop
```

### 2. Pair With the PIN

```
POST /api/v1/auth/pair
Content-Type: application/json

{"pin": "123456", "device_name": "My Desktop"}
```

### 3. Refresh a Token

```
POST /api/v1/auth/refresh
Content-Type: application/json

{"refresh_token": "d4e5f6..."}
```

## REST API

All endpoints require `Authorization: Bearer <token>` unless stated.

### Chat

| Method | Path | Description |
| --- | --- | --- |
| POST | `/api/v1/chat/send` | Send a message |
| POST | `/api/v1/chat/send/stream` | Send with SSE streaming |
| GET | `/api/v1/chat/sessions/{key}/history` | Get history |

### Sessions

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/chat/sessions` | List sessions |
| POST | `/api/v1/chat/sessions` | Create session |
| GET | `/api/v1/chat/session/{key}` | Get session |
| DELETE | `/api/v1/chat/sessions/{key}` | Delete session |

### Session Sub-resources

| Method | Path | Behavior |
| --- | --- | --- |
| GET/PATCH | `/api/v1/chat/sessions/{key}/model` | Get/set model |
| GET/PATCH | `/api/v1/chat/sessions/{key}/agent` | Get/set agent |
| GET/PATCH | `/api/v1/chat/sessions/{key}/thinking` | Get/set thinking level |
| GET/PATCH | `/api/v1/chat/sessions/{key}/name` | Get/set session name |
| GET | `/api/v1/chat/sessions/{key}/context` | Get context token usage |
| GET | `/api/v1/chat/sessions/{key}/summary` | Session summary |
| POST | `/api/v1/chat/sessions/{key}/compact` | Compact session |

### Cron Jobs

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/cron` | List all cron jobs |
| POST | `/api/v1/cron` | Create a cron job |
| PUT | `/api/v1/cron/{id}` | Update a cron job |
| DELETE | `/api/v1/cron/{id}` | Delete a cron job |
| POST | `/api/v1/cron/{id}/run` | Run a job immediately |
| POST | `/api/v1/cron/{id}/enable` | Enable a job |
| POST | `/api/v1/cron/{id}/disable` | Disable a job |

### System

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/system/version` | Get current and latest version |
| POST | `/api/v1/updates/check` | Check for updates |
| POST | `/api/v1/updates/apply` | Apply an update |
| GET | `/api/v1/updates/status` | Get update status |
| POST | `/api/v1/updates/rollback` | Rollback to previous version |
| POST | `/api/v1/system/restart` | Restart the service |

### Agents

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/agents` | List agents |
| GET | `/api/v1/agents/{id}` | Get agent info |

### Files

```
POST /api/v1/files/upload
Content-Type: multipart/form-data
```

### Other

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/tools` | List tools |
| GET | `/api/v1/models` | List models |
| GET | `/api/v1/config` | Get config |
| PUT | `/api/v1/config` | Save config |
| GET | `/api/v1/status` | Runtime status |

## WebSocket API

Connect with bearer auth:

```
ws://host:port/api/v1/ws
Authorization: Bearer <token>
```

### Protocol

Messages follow a versioned envelope:

```json
{
  "v": 1,
  "id": "cmd-1",
  "event": "message",
  "data": { ... }
}
```

### Client Events

- `message` — Send a chat message
- `approve` — Approve/reject a tool request
- `subscribe` — Subscribe to session events

### Server Events

- `welcome` — Connection established
- `message.ack` — Message received
- `message.stream` — Streaming response chunk
- `message.complete` — Message finished
- `message.thinking` — Thinking/reasoning chunk
- `tool.executing` — Tool is running
- `tool.result` — Tool result
- `approval.request` — Approval needed
- `history.updated` — History changed

## Related Pages

- [[Web-UI]]
- [[Channels]]
- [[Self-Update]]
