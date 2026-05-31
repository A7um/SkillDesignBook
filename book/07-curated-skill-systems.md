# Part IV: Curated Skill Systems — When Skills Form a Methodology

ClawHub's top 1,000 skills (Chapters 4 and 6) show what **the market installs**. A separate class of repositories shows what **expert authors ship as complete systems**: composable skills, mandatory workflows, plugin distribution, and meta-skills that teach agents how to use other skills.

This chapter is intentionally **not** ClawHub-frequency analysis. It documents reference-class curated stacks you should read even when they do not appear in download rankings — because they define how multiple skills compose into a long-running agent methodology.

### Sources

| System | URL | What it demonstrates |
|--------|-----|----------------------|
| Superpowers (Jesse Vincent / obra) | [github.com/obra/superpowers](https://github.com/obra/superpowers) | Composable workflow skills, mandatory invocation, TDD-for-skills, plugin install across harnesses |
| Superpowers release post | [blog.fsck.com/2025/10/09/superpowers](https://blog.fsck.com/2025/10/09/superpowers/) | Design intent: spec before code, subagent execution, evidence over claims |
| Addy Osmani agent-skills | [github.com/addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 19 lifecycle skills (define → plan → build → verify → review → ship) |
| OpenAI Agents SDK skills | [github.com/openai/openai-agents-python/.agents/skills](https://github.com/openai/openai-agents-python/tree/main/.agents/skills) | Repo-scoped mandatory skills + AGENTS.md triggers |
| OpenAI curated skills | [github.com/openai/skills](https://github.com/openai/skills) | Vendor-maintained skill catalog |
| mgechev skills-best-practices | [github.com/mgechev/skills-best-practices](https://github.com/mgechev/skills-best-practices) | Routing tests, skillgrade eval, authoring guide |
| VoltAgent awesome-agent-skills | [github.com/VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | Cross-vendor skill index |
| Agent Skills spec | [agentskills.io/specification](https://agentskills.io/specification) | Shared SKILL.md format across ecosystems |

---

## 7.1 What Makes a "System" Different From a Single Skill

A **single skill** answers one routed task ("deploy staging", "vet a skill", "sync docs").

A **skill system** adds:

1. **Orchestration** — skills hand off to each other in a fixed order (design → plan → execute → review → finish).
2. **Mandatory gates** — the harness or a bootstrap skill forces skill lookup *before* action, not as an optional optimization.
3. **Meta-skills** — skills that teach how to write, test, and invoke other skills (`writing-skills`, `using-superpowers`).
4. **Distribution** — plugin marketplaces (Claude, Codex, Cursor, Copilot) install the whole bundle, not file-by-file copies.

The book's ClawHub patterns (Chapter 4) still apply inside each SKILL.md. Curated systems show how to **wire** those files together.

---

## 7.2 Superpowers — Reference Architecture for Composable Workflows

[Superpowers](https://github.com/obra/superpowers) is the most widely adopted open **agentic development methodology** built entirely from skills. It is installed as a plugin on Claude Code, Codex, Cursor, Gemini CLI, Copilot CLI, OpenCode, and Factory Droid — the same skill files, adapted per harness.

### The default workflow chain

Superpowers does not rely on the model to "remember the process." Skills activate in sequence:

| Stage | Skill | What it enforces |
|-------|-------|------------------|
| 1 | `brainstorming` | No implementation until design is written and approved |
| 2 | `using-git-worktrees` | Isolated branch + clean test baseline |
| 3 | `writing-plans` | Bite-sized tasks with file paths and verification |
| 4 | `subagent-driven-development` or `executing-plans` | Per-task subagents + two-stage review (spec, then quality) |
| 5 | `test-driven-development` | RED-GREEN-REFACTOR during implementation |
| 6 | `requesting-code-review` | Review between tasks |
| 7 | `finishing-a-development-branch` | Merge/PR/discard decision |

**Design stance:** The agent checks for relevant skills before any task. Mandatory workflows, not suggestions — stated explicitly in [`using-superpowers`](https://github.com/obra/superpowers/blob/main/skills/using-superpowers/SKILL.md):

> If you think there is even a 1% chance a skill might apply to what you are doing, you ABSOLUTELY MUST invoke the skill.

Priority order when skills conflict: **user instructions (AGENTS.md / CLAUDE.md) > Superpowers skills > default system prompt.**

### Patterns worth copying

**Composable pipeline with terminal states.** Each workflow skill names exactly one skill that may follow it. `brainstorming` ends by invoking `writing-plans` — not "maybe run a plan skill." That prevents the model from skipping stages.

**Description = triggers only (CSO).** Superpowers' [`writing-skills`](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md) documents *Claude Search Optimization*: the description must say **when** to load the skill, never summarize the workflow. Testing showed that when the description included "code review between tasks," agents did one review instead of reading the two-stage flowchart in the body.

```yaml
# ❌ Description summarizes workflow — agent may skip the body
description: Use when executing plans - dispatches subagent per task with code review between tasks

# ✅ Triggers only
description: Use when executing implementation plans with independent tasks in the current session
```

**Cross-skill references without force-loading.** Required dependencies use namespaced text, not `@` file links:

```markdown
**REQUIRED SUB-SKILL:** Use superpowers:test-driven-development
```

`@` syntax force-loads files and burns context before they are needed.

**TDD applied to skill authoring.** `writing-skills` treats skill creation as RED-GREEN-REFACTOR: run pressure scenarios with subagents *without* the skill (baseline), write minimal skill text, re-run until compliant, then close rationalization loopholes. The iron law: **no skill without a failing test first** — including edits to existing skills.

**Subagent-driven development.** [`subagent-driven-development`](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/SKILL.md) dispatches a fresh subagent per plan task, then runs spec-compliance review before code-quality review — never the reverse. The controller passes full task text; subagents do not re-read the plan file.

**Rationalization tables.** Discipline skills include explicit tables mapping agent excuses to counter-responses — the same pattern as top ClawHub skills' "Never..." blocks, but targeted at *skipping the skill itself*.

### When to study Superpowers

- You are building **more than one skill** for the same agent harness.
- You need **mandatory** process (TDD, design-before-code, review gates), not optional hints.
- You distribute via **plugin marketplaces** and want one install path for users.

---

## 7.3 Other Curated Stacks (Same Idea, Different Shape)

### Addy Osmani — lifecycle engineering skills

[agent-skills](https://github.com/addyosmani/agent-skills) packages **19 skills** along the software lifecycle: define requirements, plan, implement, verify, review, ship. Each skill is independently routable; together they form a curriculum-shaped system without a single bootstrap skill like Superpowers' `using-superpowers`.

**Takeaway:** You can compose a methodology by **naming skills after lifecycle stages** and cross-linking them, even without a formal plugin wrapper.

### OpenAI Agents SDK — repo-mandatory skills

The [openai-agents-python](https://github.com/openai/openai-agents-python) repo ships skills under `.agents/skills/` and lists **mandatory usage** in [AGENTS.md](https://github.com/openai/openai-agents-python/blob/main/AGENTS.md): run verification when code changes, use implementation-strategy before API edits, generate PR summaries on handoff.

**Takeaway:** Skills define *how*; AGENTS.md defines *when*. Curated systems often split responsibility this way — Superpowers embeds "when" inside `using-superpowers`; OpenAI embeds it in AGENTS.md.

### OpenAI curated catalog

[github.com/openai/skills](https://github.com/openai/skills) is a vendor-maintained catalog (imagegen, doc, gh-fix-ci, etc.) — individual high-quality skills rather than a single workflow chain. Compare to Superpowers: **catalog vs methodology**.

### Community indexes

[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) and [mgechev/skills-best-practices](https://github.com/mgechev/skills-best-practices) aggregate skills across vendors. Use them to find exemplars; use Superpowers/Osmani/OpenAI SDK to see **system-level** wiring.

---

## 7.4 Comparison — ClawHub Top Skills vs Curated Systems

| Dimension | ClawHub top 1,000 (Ch. 4–6) | Curated systems (this chapter) |
|-----------|------------------------------|--------------------------------|
| **Evidence** | Download frequency, corpus regex | Author intent, cross-harness adoption, plugin installs |
| **Unit of analysis** | Individual SKILL.md files | Bundles + handoff graphs |
| **Routing** | Description per skill | Bootstrap skill + AGENTS.md + marketplace hooks |
| **Testing** | Often informal | Superpowers: pressure scenarios + subagent baselines |
| **Best for** | Pattern mining, exemplar quotes | End-to-end methodology design |
| **Risk** | Popularity ≠ quality | Less empirical; must read primary sources |

**Use both lenses.** Chapter 4 tells you what repeated *shapes* look like in the wild. This chapter tells you what deliberate *systems* look like when an author controls the whole bundle.

---

## 7.5 New Patterns From Curated Systems (Q–T)

These patterns appear strongly in Superpowers and peer repos. They are **not** yet validated at the ClawHub 5-skill threshold; they are included here because curated systems are reference-class by adoption, not by ClawHub rank.

### Pattern Q: Composable Workflow Pipeline

**What:** Skills form an ordered pipeline with explicit terminal states — each skill names the single allowed next skill (e.g., `brainstorming` → `writing-plans` → `subagent-driven-development` → `finishing-a-development-branch`).

**Evidence:** Superpowers basic workflow; Osmani lifecycle ordering; OpenAI handoff chain (implementation-strategy → code-change-verification → pr-draft-summary).

**When to use:** Multi-step agent work where skipping stages is the main failure mode.

### Pattern R: CSO Description (Triggers-Only)

**What:** Description contains **only** "Use when…" triggers and symptoms — never a summary of the skill's workflow. Workflow lives in the body so the agent must read it.

**Evidence:** Documented and tested in Superpowers [`writing-skills`](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md).

**When to use:** Any skill whose body contains branching flowcharts or multi-stage review — summarizing the process in the description causes shortcut behavior.

### Pattern S: Namespaced Skill References

**What:** Cross-skill dependencies written as `namespace:skill-name` with **REQUIRED SUB-SKILL** markers — not `@path` force-loads.

**Evidence:** Superpowers `superpowers:test-driven-development` pattern throughout the repo.

**When to use:** Skill ecosystems with 10+ files where eager loading would exhaust context.

### Pattern T: Pressure-Tested Authoring (TDD for Skills)

**What:** Before shipping or editing a skill, run subagent scenarios under pressure (time, sunk cost, authority) without the skill; document rationalizations; write minimal skill text; re-test until compliant.

**Evidence:** Superpowers `writing-skills` + `testing-skills-with-subagents` reference.

**When to use:** Discipline-enforcing skills (TDD, security vetting, release gates) where agents will rationalize skipping rules.

---

## 7.6 Checklist — Building Your Own Curated System

**Architecture:**
- [ ] One bootstrap or AGENTS.md layer that defines *when* skills are mandatory
- [ ] Each workflow skill names its allowed successor (terminal state or next skill)
- [ ] User/project instructions override system skills (priority table documented)

**Descriptions:**
- [ ] Every description starts with "Use when…" — no workflow summary in YAML
- [ ] Symptoms and triggers are technology-agnostic unless the skill is domain-specific

**Cross-links:**
- [ ] Required skills use namespaced references, not `@` file paths
- [ ] Optional depth in `references/` with explicit "read at step N" gates

**Quality:**
- [ ] Discipline skills have rationalization tables
- [ ] New/edited skills tested with baseline scenarios before merge
- [ ] Plugin/install docs per harness (Cursor, Codex, Claude, etc.)

**Distribution:**
- [ ] Single marketplace entry or documented install path
- [ ] Version/changelog visible to returning agents (Pattern I from Chapter 4)

---

## 7.7 Keeping This Chapter Current

Curated systems change faster than ClawHub rankings. Refresh this chapter when:

- A referenced repo adds a new **mandatory workflow skill** to its default chain
- Plugin install paths change (marketplace URLs, CLI commands)
- A curated pattern appears in **3+ independent systems** (then consider promoting it to Chapter 4 with ClawHub frequency evidence)

Run `scripts/research.py` for ClawHub data; read primary sources for Superpowers, Osmani, and OpenAI SDK when updating this chapter. See [UPDATE_GUIDE.md](../UPDATE_GUIDE.md) for the full two-layer update process.
