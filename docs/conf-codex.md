# Configuration for OpenAI codex

This is not environment variable that can tell codex not to update
itself.  So, in projects, set up an alias.  Also, codex tries to
sandbox its commands using bubblewrap which will fail in this sandbox.
```bash
# ~/AI/home/.bashrc
if [ -n "$AI_PROJECT" ]; then
    alias codex='codex -c check_for_update_on_startup=false' --dangerously-bypass-approvals-and-sandbox
fi
```
Note that an alias only applies in the interactive shell, not to `ai -w --
codex`.  For that, put a wrapper script named `codex` in a directory of
the base home placed first in the `PATH` (set in `AI_ENV`).

## The agent's home

### Triggers

The default value for `HOME_TRIGGERS` contains warnings for
`.codex/config.toml`.

## Settings the agent can't change

You can put read-only configuration for codex in
`/etc/codex/requirements.toml` by putting them in
`~/AI/etc/codex/requirements.toml` (outside the sandbox):

```toml
[rules]
prefix_rules = [
  { pattern = [{ token = "git" }, { token = "push" }], decision = "forbidden" },
]
```

Note that this doesn't simply win over the user's settings: if a value
conflicts with an enforced rule, Codex falls back to a compatible
value and notifies the user.  Requirements constrain
security-sensitive settings, including approval policy, approvals
reviewer, auto-review policy, sandbox mode, permission profiles, web
search mode, managed hooks and the MCP servers users may enable. It
also takes command rules: the page's example prompts for `git push {
pattern = [{ token = "git" }, { any_of = ["push", "commit"] }],
decision = "prompt"`, and requirements rules must use "prompt" or
"forbidden".

There is no system-wide instructions file for Codex.


## Notifications from the agent

In `~/AI/home/.codex/config.toml`, write:

```toml
[[hooks.Stop]]
[[hooks.Stop.hooks]]
type = "command"
command = "echo stop >\"${AI_NOTIFY:-/dev/null}\""

[[hooks.PermissionRequest]]
[[hooks.PermissionRequest.hooks]]
type = "command"
command = "echo permission_prompt >\"${AI_NOTIFY:-/dev/null}\""
```
