## Architecture Verification Report: rebrand-spx-to-nvsx

### Summary
| Dimension | Status |
|-----------|--------|
| Design Patterns | Issues |
| Project Conventions | Deviations |
| Dependency Direction | OK |
| Library Opportunities | 0 found |

---

### Issues

#### 1. WARNING (Should fix)

**W1 — Missing `## Ngữ cảnh NukeViet` section in 2 skills**

Spec requirement (nvsx-workflow-branding/spec.md): "Mỗi SKILL.md PHẢI có section `## Ngữ cảnh NukeViet`"

Missing from:
- `/Users/huy/Dev/www/nukevietskill/.claude/skills/nvsx-archive/SKILL.md`
- `/Users/huy/Dev/www/nukevietskill/.claude/skills/nvsx-git-pull/SKILL.md`

6 of 8 skills have the section. These two do not. The spec says "mỗi" (every) — no exceptions.

Same gap in `.augment/skills/` counterparts:
- `/Users/huy/Dev/www/nukevietskill/.augment/skills/nvsx-archive/SKILL.md`
- `/Users/huy/Dev/www/nukevietskill/.augment/skills/nvsx-git-pull/SKILL.md`

---

**W2 — Double frontmatter block in 5 skills and their command mirrors**

Files with a second `---`-delimited block immediately after the primary frontmatter:

Skills:
- `/Users/huy/Dev/www/nukevietskill/.claude/skills/nvsx-archive/SKILL.md` (lines 1–8: two `---` blocks, second contains `model: claude-sonnet-4-5`)
- `/Users/huy/Dev/www/nukevietskill/.claude/skills/nvsx-apply/SKILL.md`
- `/Users/huy/Dev/www/nukevietskill/.claude/skills/nvsx-ff/SKILL.md`
- `/Users/huy/Dev/www/nukevietskill/.claude/skills/nvsx-plan/SKILL.md`
- `/Users/huy/Dev/www/nukevietskill/.claude/skills/nvsx-vibe/SKILL.md`

Commands (mirrors of above):
- `/Users/huy/Dev/www/nukevietskill/.claude/commands/nvsx-archive.md`
- `/Users/huy/Dev/www/nukevietskill/.claude/commands/nvsx-apply.md`
- `/Users/huy/Dev/www/nukevietskill/.claude/commands/nvsx-ff.md`
- `/Users/huy/Dev/www/nukevietskill/.claude/commands/nvsx-plan.md`
- `/Users/huy/Dev/www/nukevietskill/.claude/commands/nvsx-vibe.md`

The second block (`--- model: claude-sonnet-4-5 ---`) is not valid YAML frontmatter — it will be parsed as literal Markdown content (a horizontal rule followed by text). This is a structural defect: the `model` directive is silently ignored by any frontmatter parser, and the content appears as noise in the rendered skill body. The other 3 skills (nvsx-verify, nvsx-git-pull, nvsx-apply-with-log) do not have this issue, confirming it is not intentional convention.

---

**W3 — `nvsx-impl-verifier` referenced in spec but no corresponding agent file exists**

`/Users/huy/Dev/www/nukevietskill/openspec/specs/subagent-orchestration/spec.md` line 33 lists `nvsx-impl-verifier` as a valid workspace subagent. No such file exists in `.claude/agents/`. The 9 agents present are: nvsx-arch-verifier, nvsx-doc-lookup, nvsx-log-analyzer, nvsx-plan-verifier, nvsx-researcher, nvsx-test-verifier, nvsx-uiux-designer, nvsx-uiux-verifier, nvsx-verifier.

The spec's authoritative list is now stale — it names a subagent that does not exist. Any rule or workflow that routes to `nvsx-impl-verifier` will silently fail.

---

#### 2. SUGGESTION (Nice to fix)

None.

---

### Checklist Results (per verify focus points)

| Check | Result |
|-------|--------|
| 8 nvsx-* skill dirs with SKILL.md | PASS — all 8 present |
| 8 nvsx-* command files | PASS — all 8 present |
| 9 nvsx-* agent files | PASS — all 9 present |
| Vietnamese frontmatter (name/description) | PASS — all files |
| `## Ngữ cảnh NukeViet` in every skill | FAIL — missing in nvsx-archive, nvsx-git-pull (W1) |
| No spx- refs in any nvsx-* file | PASS — grep returns empty |
| config.yaml uses nvsx- subagent names | PASS |
| subagent-orchestration spec.md uses nvsx- names | PASS (but nvsx-impl-verifier ghost ref — W3) |
| 7 augment skills exist and match .claude | PASS — all 7 match exactly |
| No spx-* files/dirs in .claude/ or .augment/skills/ | PASS |

---

### Final Assessment

2 warnings found. Fix before archiving — warnings are not optional.

Priority order: W1 (spec compliance, affects NukeViet context injection), W2 (structural defect in frontmatter, silently drops model directive), W3 (stale spec reference to non-existent agent).
