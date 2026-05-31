# Pattern Candidates

Patterns that appear in 3–4 skills in the current top 20 but haven't reached the 5-skill threshold for book inclusion. Tracked across cycles so we can see rising patterns before they qualify.

## Format

```markdown
## `<pattern-name>`
- First seen: YYYY-MM-DD
- Cycle history: YYYY-MM-DD (N skills), YYYY-MM-DD (N skills), ...
- Sample skills: [skill-a](https://clawhub.ai/skills/skill-a), [skill-b](https://clawhub.ai/skills/skill-b)
- Notes: <what it looks like; how it differs from existing patterns>
```

When a candidate reaches 5+ skills in the top 1,000 (not just top 20), promote it to `book/04-skill-patterns.md` and move its entry to the changelog.

---

## Curated-system patterns (documented in Ch 7; awaiting ClawHub frequency)

These are reference-class patterns from [Superpowers](https://github.com/obra/superpowers) and peer repos. Listed here until corpus analysis confirms ≥5 independent ClawHub skills.

## `composable-workflow-pipeline` (Pattern Q)
- First seen: 2026-05-31
- Source: Superpowers, Osmani lifecycle, OpenAI SDK handoff chain
- Notes: Ordered skills with explicit terminal states; see `book/07-curated-skill-systems.md`

## `cso-description-triggers-only` (Pattern R)
- First seen: 2026-05-31
- Source: Superpowers `writing-skills` (empirically tested)
- Notes: Description must not summarize workflow; see Ch 7 §7.5

## `namespaced-skill-references` (Pattern S)
- First seen: 2026-05-31
- Source: Superpowers cross-skill `REQUIRED SUB-SKILL` markers

## `pressure-tested-skill-authoring` (Pattern T)
- First seen: 2026-05-31
- Source: Superpowers `writing-skills` TDD-for-skills methodology

---
