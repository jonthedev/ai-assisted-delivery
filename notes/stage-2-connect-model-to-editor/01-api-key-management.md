# Lesson: API key management

- Source: https://docs.z.ai/devpack/notice/api-key-management.md
- Date: 2026-12-17
- Status: read

## Key ideas

- Since 2026-10-16, the key type is fixed at creation and **determines billing**, regardless of endpoint:
  - **Standard key** → pay-as-you-go against balance/bundles. Never touches plan quota, even with an active plan.
  - **Coding Plan key** (Personal/Team entry point) → draws plan quota; calls stop when the plan expires.
  - **Compatible** (legacy pre-cutoff keys) → endpoint-dependent: coding endpoint → plan quota, standard endpoint → balance.
- Gotcha: an expired plan does **not** auto-fall back to pay-as-you-go on the plan endpoint — create a Standard key and swap it in (endpoint can stay the same).

## My key inventory (2026-12-17)

| Key | Type | Decision |
|---|---|---|
| `jdev-online` | Personal Coding Plan | **in use in Zed** — agent calls draw plan quota |
| `chat-zai-personal` | Personal Coding Plan | unused duplicate — **deleted 2026-12-17** |
| default key (CJK name) | Compatible (legacy) | unused, origin unclear → delete; compat keys can still draw plan quota via the coding endpoint |

## Settings that worked

- Zed → z.ai provider, key `jdev-online` (Personal Coding Plan), models set in Zed settings. Billing confirmed: plan quota, not balance.
