# Channels

Lele exposes the same agent runtime through multiple messaging channels.

## General Pattern

Channels live under `channels` in config:

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN",
      "allow_from": ["123456789"]
    }
  }
}
```

After configuring, start:

```bash
lele gateway
```

## Session Unification

All channels participate in a unified routing system. This means:

- The same user across Telegram, Discord, and Web shares session context via identity linking
- `peer_kind` and `peer_id` metadata route conversations correctly
- Groups remain isolated per-channel
- 38 routing tests including cross-channel scenarios

## Channel Reference

### Telegram
- **Fields**: `enabled`, `token`, `allow_from`
- Supports approval flows and Groq voice transcription

### Discord
- **Fields**: `enabled`, `token`, `allow_from`
- Supports Groq voice transcription

### WhatsApp
- **Fields**: `enabled`, `bridge_url`, `allow_from`
- Depends on an external bridge endpoint

### Feishu
- **Fields**: `enabled`, `app_id`, `app_secret`, `encrypt_key`, `verification_token`, `allow_from`

### Slack
- **Fields**: `enabled`, `bot_token`, `app_token`, `allow_from`
- Supports Groq voice transcription

### LINE
- **Fields**: `enabled`, `channel_secret`, `channel_access_token`, `webhook_host`, `webhook_port`, `webhook_path`, `allow_from`

### OneBot
- **Fields**: `enabled`, `ws_url`, `access_token`, `reconnect_interval`, `group_trigger_prefix`, `allow_from`

### QQ
- **Fields**: `enabled`, `app_id`, `app_secret`, `allow_from`

### DingTalk
- **Fields**: `enabled`, `client_id`, `client_secret`, `allow_from`

### MaixCam
- **Fields**: `enabled`, `host`, `port`, `allow_from`

### Native
- **Fields**: `enabled`, `host`, `port`, `token_expiry_days`, `pin_expiry_minutes`, `max_clients`, `cors_origins`, `session_expiry_days`, `max_upload_size_mb`, `upload_ttl_hours`
- Powers the local REST + WebSocket client API

### Web
- **Fields**: `enabled`, `host`, `port`
- Served by `lele gateway`

## Channel Initialization Rules

The gateway only initializes a channel when its required config is present:
- Telegram/Discord require a token
- WhatsApp requires a bridge URL
- OneBot requires a WebSocket URL
- Native requires `enabled=true`

## Related Pages

- [[Client-API]]
- [[Web-UI]]
- [[Session-and-Workspace]]
