# Configuration for Kimi

## Notifications from the agent

In `~/AI/home/.kimi/config.toml`:

```toml
[[hooks]]
event = "Notification"
matcher = "permission_prompt"
command = 'echo permission_prompt >"${AI_NOTIFY:-/dev/null}"'

[[hooks]]
event = "Stop"
command = 'echo stop >"${AI_NOTIFY:-/dev/null}"'
```
