# Ways of working — AI-assisted delivery is process engineering

- Source: conversation — the synthesis behind AGENTS-GUIDE.md, the scenarios, and skills
- Date: 2026-12-22
- Status: done — condensed into the README's *Why this exists* section

## The realization

AI-assisted delivery — AGENTS.md, SKILL.md, the whole stack — is **process engineering**: describing the ways of working so that work is faster and held to a standard. The files are almost incidental; what you're writing is process, made machine-readable for the first time.

## Key ideas

- **Speed comes from not re-deciding.** Every rule in an AGENTS.md is a decision made once — never re-explained, never guessed. The tenth endpoint is faster than the first because the pattern was written down.
- **Standard comes from decisions applied identically every time.** Same error envelope everywhere; migrations always forward-only; review always before landing.
- **The compounding loop: work → failure → scar → rule → better work.** Quality doesn't stay constant; it ratchets. This is "promote scars upstream" as an engine, not a slogan.
- **Process defines the floor, not the ceiling.** Good process prevents bad work; it doesn't produce great work by itself. Taste, architecture judgment, and product decisions stay human — the process guarantees "meets the criteria," and choosing good criteria stays mine.
- **Over-processing is the counter-risk.** A process heavier than the work it governs becomes its own drag. The ~100-line split rule is the guardrail.
- **The genuinely new thing:** process docs always existed (coding standards, definition-of-done, runbooks) and always failed the same way — nobody read them at the moment of work. AGENTS.md/SKILL.md change the consumption model: the process loads into the worker's context automatically, every time, at the point of action. The training plan is finally read, because it's handed over at kickoff.

## The sequencing insight

**AGENTS.md is written from intent; skills are earned from evidence.**

1. Day 1: paste the closest scenario, fill brackets — the always-on floor, drafted from decisions already made.
2. Over time: patterns recur and mature (e.g., the data-fetching composable rule starts as one AGENTS.md line, then grows into a procedure).
3. When a pattern is long and only sometimes relevant, promote it into a skill. Each skill is traceable to real friction.

## Platform engineering tie

This is the discipline discovered during the foundation phase: designing the system of work so product teams ship faster and more reliably. Doing it for a team of one — and the CRM is the first product built end-to-end on this paved road, which is the case study.

## Questions / follow-ups

- Test the loop under load: when the CRM build produces its first friction, write the rule and see whether the next task actually benefits.
