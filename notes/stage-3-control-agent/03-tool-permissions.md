# Lesson: Tool permissions

- Source: https://zed.dev/docs/ai/tool-permissions.md
- Date: 2026-12-20
- Status: read

## Key ideas

- Tool permissions gate **individual tool calls**: allowed, denied, or confirmed (ask every time). "Always confirm terminal commands" is the canonical setup.
- Permissions apply per tool — terminal commands, file edits, path access, etc.
- Relationship to profiles (the two-gate model): the profile decides whether the tool is available at all; the permission decides how each call is approved. A tool available in the profile can still be set to always-confirm.
- Least-privilege default: blanket-allow only tools that are cheap and safe; confirm anything that mutates the repo, runs commands, or leaves the machine.
- Connects to the boot.dev best-practices temperament: loud failures and explicit contracts — a permission prompt *is* an explicit contract for a side effect.

## Mental model

- Profile = what's on the toolbelt. Permissions = the holster check on every draw.

## Settings that worked

- (will be recorded when the read-only/write profiles are configured)

## Questions / follow-ups

- (none)
