# Lesson: Agent profiles

- Source: https://zed.dev/docs/ai/agent-profiles.md
- Date: 2026-12-20
- Status: read

## Key ideas

- A profile is a named set deciding **which tools the agent can use at all** (plus the agent's default behavior). If a tool isn't available in the active profile, the agent cannot use it — full stop.
- Zed ships built-in profiles (write-style and ask-style) and supports custom ones in settings.
- **Profiles vs. Tool Permissions** — the core distinction:

  | Setting | Controls | Example |
  |---|---|---|
  | Agent profile | Whether a tool is available in a profile | Disable terminal in a read-only profile |
  | Tool permissions | Whether a permission-gated tool call is allowed, denied, or confirmed | Always confirm terminal commands |

  Two gates in sequence: *available?* (profile) → *allowed / confirmed?* (permissions).

## Mental model

- Profile = what's on the toolbelt. Tool permissions = the check on every draw.

## Settings that worked

- (pending — setting up the read-only + write profiles is the stage's practical item)

## Questions / follow-ups

- Build the read-only and write profiles (learning-path stage-3 practical item).
