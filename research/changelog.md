# Update Changelog

Append one dated block per `scripts/research.py` run. A "no changes" cycle is still a valid entry.

## Entry template

```markdown
## YYYY-MM-DD

### Pipeline run
- Fetched: N skills, matched M to SKILL.md

### Changes made
- book/<file>: <what and why, with evidence>

### Considered but rejected
- <candidate pattern>: <why not — e.g., only 3 skills, below threshold>

### Notes
- <anything worth flagging for next cycle>
```

---

## 2026-05-31

### Pipeline run
- Fetched: 1000 skills, matched 0 to SKILL.md (openclaw/skills clone unavailable; API counts valid)
- Prior structural snapshot: 2026-04-19 (990 matched)

### Changes made
- `book/07-curated-skill-systems.md`: New Part IV chapter — Superpowers, Osmani lifecycle, OpenAI SDK; patterns Q–T
- `book/06-top1000-analysis.md`: Top 20 download counts refreshed from API; snapshot note added
- `book/04-skill-patterns.md`: Replaced dropped `review-code` exemplar; link to Ch 7
- `book/01-philosophy.md`: Annotated `academic-deep-research` as reference-class (dropped from top-1,000)
- `book/14-source-catalog.md`: Superpowers sources + UPDATE_GUIDE; fixed review-code/solo-review labels
- `book/02-writing-the-description.md`: CSO rule (Pattern R) cross-reference
- `book/SUMMARY.md`, `book/README.md`, `README.md`: Ch 7 + UPDATE_GUIDE navigation
- `research/findings/2026-05-31.md`: Agent findings for this cycle

### Considered but rejected
- Promoting patterns Q–T to Chapter 4: curated-system evidence only; ClawHub 5-skill threshold not met
- Updating Ch 4/6 frequency tables from 2026-05-31 run: 0 SKILL.md matches made frequency diffs invalid

### Notes
- Clone `openclaw/skills` when available and re-run pipeline for full structural refresh
- `skillscan` and `auto-updater` need structural analysis when corpus accessible

## 2026-04-19

### Pipeline run
- Fetched: 1000 skills, matched 990 to SKILL.md
- Initial UPDATE_GUIDE.md + `scripts/research.py` landed (no book content changes in that commit)
