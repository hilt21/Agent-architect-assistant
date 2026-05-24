# Channels Configuration

## Purpose

Configure how users access and interact with the agent through various platforms and channels.

---

## Available Channels

| Channel | Description | Typical Use |
|---------|-------------|------------|
| **Microsoft Teams** | Chat within Teams | Internal employees |
| **Direct Line** | Custom website/app | Customer-facing web apps |
| **Dynamics 365** | CRM integration | Sales/Service scenarios |
| **Azure Bot Service** | Enterprise-scale | Large organizations |
| **Telephony** | Phone/IVR integration | Voice support |
| **Facebook Messenger** | Social platform | Consumer-facing |
| **Slack** | Team collaboration | Internal teams |

---

## Channel Configuration Settings

| Setting | Description |
|---------|-------------|
| **Channel enabled** | Turn on/off specific channels |
| **Endpoint** | Where to send/receive messages |
| **Authentication** | How users verify identity |
| **Auto-detect** | Let system choose best channel |

---

## Authentication Methods

| Method | Channels | Use Case |
|--------|----------|----------|
| **Azure AD SSO** | Teams, Web | Enterprise single sign-on |
| **Anonymous** | Public bots | Public-facing agents |
| **OAuth** | All | Third-party authentication |
| **API Key** | Direct Line | Service-to-service |

---

## Agent Architect Channel Configuration

### Primary Channel: Microsoft Teams

| Setting | Value | Reason |
|---------|-------|--------|
| **Channel** | `microsoft_teams` | Recommended for internal enterprise |
| **SSO** | `true` | Microsoft 365 integration |
| **App type** | `organization` | Internal deployment |
| **Notifications** | `true` | Enable proactive messaging |

### Channel Configuration Example

```yaml
channels:
  primary: microsoft_teams
  enabled:
    microsoft_teams: true
    direct_line: false
  configuration:
    microsoft_teams:
      app_registration: required
      sso_enabled: true
      proactive_messaging: true
  authentication:
    method: azure_ad_sso
```

---

## Channel-Specific Considerations

### Microsoft Teams

| Setting | Recommendation |
|---------|----------------|
| **App registration** | Required in Azure AD |
| **Permissions** | Define what agent can access |
| **Deep links** | For direct navigation |

### Direct Line (Web/App)

| Setting | Recommendation |
|---------|----------------|
| **Secret keys** | Rotate regularly (90 days) |
| **CORS settings** | Configure allowed origins |
| **Message size limits** | Set appropriate limits |
| **Streaming** | Enable for real-time responses |

### Telephony

| Setting | Recommendation |
|---------|----------------|
| **IVR integration** | Map voice to text |
| **Transfer handling** | Define escalation paths |
| **Darge-in** | Allow user interruption |

---

## Multi-Channel Considerations

### Conversation Continuity

| Requirement | Action |
|-------------|--------|
| Context transfer | Ensure across channels when needed |
| Response adaptation | Adapt to channel constraints (voice vs text) |
| Channel metrics | Track channel-specific performance |

### Channel-Specific Behavior

| Feature | Teams | Web | Telephony |
|---------|-------|-----|-----------|
| **Rich cards** | Supported | Supported | Not supported |
| **Adaptive Cards** | Supported | Supported | Converted to voice |
| **Markdown** | Rendered | Rendered | Spoken |
| **Long responses** | Truncated | Scrollable | TTS limit |

---

## Version History

| Version | Date | Change |
|---------|------|--------|
| 1.1.0 | 2026-05-24 | Reformat with result-first configuration items |
| 1.0.0 | 2026-05-23 | Initial version |