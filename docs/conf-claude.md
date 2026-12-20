# Configuration for Claude

The default value of `AI_PROJECT_ENV` contains `DISABLE_AUTOUPDATER=1`
so automatic updates are disabled, see
[Configuration](../README.MD#configuration).

Because of the [home overlay](../README.md#the-agents-home), the login
credentials of Claude will be refreshed in the project overlay only.
You can [`--promote`](../README.md#promoting-a-change) them at the end
of the session.  However, when several sessions run concurrently, that
generally means that you will be requested from `/login` into Claude
from time to time.  It you would like to avoid that, you can set up a
long-lived token: generate one with `claude setup-token` and give it
to every session in `AI_ENV`.

## The agent's home

### Triggers

The default value for `HOME_TRIGGERS` contains warnings for Claude
settings (hooks, permissions), its instructions (`CLAUDE.md`,
`rules/`, the projects' memory) and its program.

### Files to ignore in the report

Claude Code's `~/.claude.json` (holding the MCP servers) is present in
the list `HOME_IGNORE` because Claude Code rewrites it at every start,
so, without this, it would always show in the reports at the end of `ai`.

### Promoting instructions or skills from a project

To give Claude an instruction for every project from within one
("never push", say), have it write the instruction in a file of its
own in `~/.claude/rules/`, which Claude Code reads in every project,
rather than in `~/.claude/CLAUDE.md`.  The summary at exit shows each
of these files apart, and promoting one copies it alone: promoting
`CLAUDE.md` would copy the project's whole version, made from the base
one as it was when the project first changed it, and so undo what
changed in the base since.  A line of the base `~/.claude/CLAUDE.md`
can ask the agent to work this way:

```markdown
To change your instructions for all projects, write a new file in
~/.claude/rules/, one per subject, and ask me to promote it with
ai --promote.
```

*Remark.* A skill is a directory: Claude Code finds the skills in
`~/.claude/skills/` at startup, so promoting the directory is
enough. A plugin isn't: Claude Code keeps its files in
`~/.claude/plugins/cache/`, records the install in
`~/.claude/plugins/installed_plugins.json` (and its marketplace in
`known_marketplaces.json` and `marketplaces/`), and enables it in
`~/.claude/settings.json`. Promoting all of these would also bring the
project's other changes to the two JSON files, which hold every
plugin.  Rather install plugins in a session without `-w`, for all
projects.

## Settings the agent can't change

Claude Code reads its managed settings and instructions from
`/etc/claude-code`, and nothing overrides them:

```sh
mkdir -p ~/AI/etc/claude-code
cd ~/AI/etc/claude-code
echo 'Commit on a branch, and never push: I fetch your commits myself.' >CLAUDE.md
echo '{ "permissions": { "deny": ["Bash(git push *)"] } }' >managed-settings.json
```

## Notifications from the agent

In `~/AI/home/.claude/settings.json` (merge the `hooks` key with what
the file already holds):

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "permission_prompt",
        "hooks": [{"type": "command",
                   "command": "echo permission_prompt >\"${AI_NOTIFY:-/dev/null}\""}]
      },
      {
        "matcher": "elicitation_dialog",
        "hooks": [{"type": "command",
                   "command": "echo elicitation_dialog >\"${AI_NOTIFY:-/dev/null}\""}]
      }
    ],
    "Stop": [
      {
        "hooks": [{"type": "command",
                   "command": "echo stop >\"${AI_NOTIFY:-/dev/null}\""}]
      }
    ]
  }
}
```

`Stop` runs at the end of each of Claude's turns. Claude Code also
reports `idle_prompt` when it has waited for you for a while after a
turn: add it like the others if you want a reminder.
