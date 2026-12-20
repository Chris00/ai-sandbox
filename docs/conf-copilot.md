# Configuration for Copilot

The default value of `AI_PROJECT_ENV` contains
`COPILOT_AUTO_UPDATE=false` so automatic updates are disabled, see
[Configuration](../README.MD#configuration).

## Triggers

The default value for `HOME_TRIGGERS` contains warnings for Copilot 
`.copilot/hooks` and `.copilot/settings.json`.

## Notifications from the agent

In a file of `~/AI/home/.copilot/hooks/`, say `ai.json`:

```json
{
  "version": 1,
  "hooks": {
    "notification": [
      {
        "type": "command",
        "matcher": "^elicitation_dialog$",
        "bash": "echo elicitation_dialog >\"${AI_NOTIFY:-/dev/null}\""
      },
      {
        "type": "command",
        "matcher": "^permission_prompt$",
        "bash": "echo permission_prompt >\"${AI_NOTIFY:-/dev/null}\""
      }
    ],
    "agentStop": [
      {
        "type": "command",
        "bash": "echo stop >\"${AI_NOTIFY:-/dev/null}\""
      }
    ]
  }
}
```

`notification` runs for all the CLI's notifications (permission
requests, questions, the agent being idle), hence the general `input`.
