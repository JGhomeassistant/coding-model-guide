# Coding Model Guide for Cursor (Grok Build) Agents

- **Last reviewed:** 2026-12-01
- **Next review:** 2027-01-01 (monthly, around the 1st). Re-check sooner if Grok 4.8 or a new Composer ships (Grok 4.8 was in limited trials in late November with no release date), Gemini 3.8 Flash's price doubles (2027-01-01), Cursor phases out Composer 2.5's Kimi base, or the external allowance runs out early.
- **Applies to:** every coding agent working in Cursor, both cloud agents and the IDE. Cursor was renamed **Grok Build** on 2026-11-30 ([announcement](https://grok.com/news/cursor-is-now-grok-build)); the app, agents, and third-party models work as before, and this guide uses both names. From 2026-12-07, tag `@Build` instead of `@Cursor` in Slack, GitHub, and similar apps.
- **Precedence:** this guide overrides any model table in a plan, spec, or AGENTS.md. If they conflict, follow this guide and flag the conflict to the owner.

---

## 1. Hard rules (read first)

1. **Use included models by default.** Composer 2.5 and Grok 4.7 (also Grok 4.6 and 4.5) draw from the plan's included-models pool. Third-party models (Claude, Gemini, Muse) bill a small, limited external allowance at API list price.
2. **Run at standard speed.** Do not use Fast mode unless the owner asks for speed. Grok 4.7 Fast costs 2x the standard rate, and Composer 2.5 Fast costs 6x on input.
3. **Set the model and effort explicitly on every launch, then verify them.** After launching, confirm in the run details that the agent is on the intended model and effort. Per the docs, custom subagents inherit the parent's model unless their `model` field says otherwise, while built-in subagents (Explore, Bash, Browser) pick their own model ([Grok Help, Available models](https://grok.com/help/models-and-usage/available-models)). Report any mismatch to the owner.
4. **Every external-model escalation needs the owner's OK for that specific task.** State the model, the effort, the reason, and the estimated cost using the per-task figures below.
5. **Never run Sonnet 5.5 above High.** At matched quality, Opus 5.5 Medium or High costs the same or less.
6. **Never use Extra High (xhigh) or Max effort on an external model, or any Fable model, without a specific OK from the owner.**
7. **Never name an external model for a subagent unless it is approved.** Named third-party subagents bill the external allowance even when the parent runs on an included model.
8. **Compare models by measured cost per completed task at matched quality.** Never compare by per-token price or by effort label; effort levels are calibrated differently for each model.
9. **Keep long-context work under 256k input on Grok 4.7.** Input above 256k bills at 2x (the "Grok 4.7 500k" rate). Split refactors into chunks.
10. **Report spend.** Tell the owner when a run is unusually long or costly, or when the external allowance is draining early in the cycle.
11. **Do not use Gemini 4 Carbon or Gemini 4 Argon** without a specific OK. Their introductory prices ended 2026-11-30, and at the new $4 / $20 rate they cost about 2 to 6 times more per task than a Gemini 4 Neon setting that scores as high or higher (CursorBench 4.1; Bug Hunt Bench).
12. **Do not depend on OpenAI models (GPT-5.6).** They were no longer in Cursor's model price list on 2026-12-01, and OpenAI is ending its contract with Cursor.

## 2. Defaults by category

| Category | Default (included) | Escalate to (owner OK per task) | When to escalate | Gap vs default |
|---|---|---|---|---|
| Planning / architecture | Grok 4.7 **Extra High** | Gemini 4 Neon **Medium** (fallback: Opus 5.5 **Medium**) | New architecture, unfamiliar codebase, decisions costly to reverse | Neon Medium +9.1 pts; Opus Medium +1.4 pts (a tie) on CursorBench 4.1 |
| GUI / front-end design | Grok 4.7 **High** (UI inside an existing design system) | Opus 5.5 **Medium** | New visual design, landing pages, anything judged on looks | Large: Grok 4.7 trails Opus 5.5 by 181 Elo (WebDev) and 86 Elo (Design Arena) |
| Bulk implementation | Composer 2.5 (standard speed) for scoped work; Grok 4.7 **High** for ambiguous multi-file work | Scoped: Sonnet 5.5 **High**. Hard multi-file: Opus 5.5 **Medium** | Only after two failed attempts on included models | Large on hard ambiguous tasks; not measured on scoped tasks |
| Debugging / code review | Grok 4.7 **Extra High** | Gemini 4 Neon **Medium** (Anthropic alternative: Sonnet 5.5 **High**) | Bug still open after two tries; pre-merge review of important PRs | Large: +19.3 bugs fixed out of 105 (Bug Hunt Bench, Neon re-run 2026-11-25) |
| Quick edits / small tasks | Composer 2.5 (standard speed) | None | Not applicable | Not measured |
| Long-context refactors | Grok 4.7 **High**, chunks under 256k | Opus 5.5 **Medium** (1M context, no surcharge) | Only when one pass truly needs more than 256k | Moderate: 76.7% vs 84.7% on AA-LCR |

**No default or escalation changed in the 2026-12-01 review.** See `CHANGELOG.md` for what was re-checked.

Composer 2.5 has no effort setting, only standard and Fast speeds.

## 3. How cost is counted

- **Effective dollars:** the tokens a model actually used per task, times list price (cache included), as the benchmarks report. A model that is cheap per token but burns many more tokens shows its true, higher cost here.
- **Tasks per $20:** $20 divided by cost per task. This shows how fast the external allowance burns, and applies only to third-party models.
- **Included models** (Grok 4.7, Grok 4.6, Grok 4.5, Composer 2.5) cost $0 of the external allowance. Their dollar figures are list-price equivalents that apply only once the included pool runs out. Cursor does not publish the pool's size. (On the new X Subscription plans the pool refreshes weekly; legacy Pro-style plans keep two monthly pools.)
- **$ per solved task** (cost divided by score) favors cheap low-effort settings that solve less, so compare at matched score as well.

## 4. Evidence by category

### 4.1 Planning / architecture

No benchmark isolates planning with cost data. The proxies are CursorBench 4.1 (overall; it includes planning problems) and the Artificial Analysis Intelligence Index.

| Model + effort | CursorBench 4.1 | $/task | Tokens/task | $ per solved | Tasks per $20 | AA Index (cost per index task) |
|---|---|---|---|---|---|---|
| Grok 4.7 High (included) | 46.0% | $6.88 | 65,850 | $14.96 | pool | n/a |
| Grok 4.7 Extra High (included) | 48.6% | $10.19 | 90,268 | $20.97 | pool | n/a |
| Opus 5.5 Low | 42.7% | $1.43 | 19,497 | $3.35 | 14.0 | 42 ($0.55) |
| Opus 5.5 Medium | 50.0% | $2.85 | 39,736 | $5.70 | 7.0 | 51 ($1.34) |
| Opus 5.5 High | 54.5% | $3.87 | 56,162 | $7.10 | 5.2 | 54 ($1.82) |
| Sonnet 5.5 High | 43.8% | $1.41 | 43,088 | $3.22 | 14.2 | 47 ($0.88) |
| Sonnet 5.5 Extra High | 49.9% | $3.13 | 112,299 | $6.27 | 6.4 | 52 ($2.01) |
| Sonnet 5.5 Max | 54.4% | $8.63 | 342,273 | $15.86 | 2.3 | 56 ($5.46) |
| Gemini 4 Neon Medium | 57.7% | $3.07 | 47,059 | $5.32 | 6.5 | n/a |
| Gemini 4 Neon High | 63.7% | $6.54 | 88,596 | $10.27 | 3.1 | n/a |
| Gemini 4 Hydrogen Medium | 46.4% | $1.28 | 43,606 | $2.76 | 15.6 | n/a |
| Gemini 4 Hydrogen High | 57.3% | $4.57 | 113,807 | $7.98 | 4.4 | n/a |
| Gemini 4 Carbon Medium (2026-12-01 price) | 60.4% | $14.44 | 103,189 | $23.91 | 1.4 | n/a |

Sources: [CursorBench 4.1](https://cursor.com/cursorbench) (re-read 2026-12-01; no new results since 2026-11-18). Carbon's cost is derived: CursorBench measured it at the introductory price, and every Carbon rate doubled on 2026-12-01, so the per-task cost is 2x the published $7.22. AA Index figures (mid-October) via [Lindy](https://www.lindy.ai/blog/sonnet-5-5-vs-opus-5-5), citing Artificial Analysis.

### 4.2 GUI / front-end design

No UI benchmark publishes tokens, cost per task, or (for most rows) effort level, so the cost side of this category cannot be measured and the escalation pick is inferred.

| Model | LMArena WebDev Elo | Design Arena UI Elo | Gap vs Grok 4.7 (WebDev / Design) | Output $/M |
|---|---|---|---|---|
| Claude Fable 5.2 | 1822 | 1388 | +183 / +108 | $40 |
| Claude Opus 5.5 | 1820 | 1366 | +181 / +86 | $20 |
| Claude Sonnet 5.5 | 1773 | 1373 | +134 / +93 | $10 |
| Gemini 4 Carbon | 1769 | 1365 | +130 / +85 | $20 (from 2026-12-01) |
| Gemini 4 Neon | 1765 | 1347 | +126 / +67 | $15 |
| Gemini 4 Hydrogen | 1701 | 1331 | +62 / +51 | $7.50 |
| Muse Wonder | 1646 | 1359 | +7 / +79 | $20 |
| Grok 4.7 (included) | 1639 | 1280 | baseline | $6 |
| Grok 4.6 (included) | 1618 | 1275 | -21 / -5 | $6 |
| Claude Haiku 5.5 | 1595 | 1260 | -44 / -20 | $0.50 |

Sources: [LMArena WebDev](https://arena.ai/leaderboard/code/webdev) via [llmbenchmark.ai](https://llmbenchmark.ai/benchmarks/lmarena-webdev); [Design Arena](https://llmbenchmark.ai/benchmarks/design-arena-ui) (both read 2026-12-01). Opus 5.5 and Sonnet 5.5 are only 7 Elo apart on Design Arena, but Opus leads WebDev by 47 Elo, so Opus 5.5 Medium stays the pick. Fable 5.2 adds almost nothing over Opus at twice the price.

### 4.3 Bulk implementation

**Terminal-Bench 4.0** (Anthropic's runs in Claude Code; Sonnet re-priced after its 2026-10-07 cache cut):

| Model + effort | Score | $/attempt | $ per solved | Attempts per $20 |
|---|---|---|---|---|
| Sonnet 5.5 Low | 20.0% | $0.62 | $3.10 | 32.3 |
| Sonnet 5.5 Medium | 28.8% | $0.68 | $2.36 | 29.4 |
| Sonnet 5.5 High | 43.0% | $1.46 | $3.40 | 13.7 |
| Sonnet 5.5 Extra High | 61.5% | $4.34 | $7.06 | 4.6 |
| Sonnet 5.5 Max | 70.6% | $10.44 | $14.79 | 1.9 |
| Opus 5.5 Low | 38.5% | $1.29 | $3.35 | 15.5 |
| Opus 5.5 Medium | 57.6% | $2.94 | $5.10 | 6.8 |
| Opus 5.5 High | 64.2% | $3.88 | $6.04 | 5.2 |
| Opus 5.5 Extra High | 66.4% | $7.35 | $11.07 | 2.7 |
| Opus 5.5 Max | 64.8% | $11.24 | $17.35 | 1.8 |

Source: [claudefa.st](https://claudefa.st/blog/models/claude-sonnet-vs-opus), from Anthropic's launch charts.

**SWE-bench Pro subset** (Anthropic; not comparable to the public leaderboard; Sonnet Low and Medium not reported):

| Model + effort | Solved | $ per solved task | Solved tasks per $20 |
|---|---|---|---|
| Sonnet 5.5 High | 87.6% | $0.11 | 182 |
| Opus 5.5 Low | 87.4% | $0.12 | 167 |
| Opus 5.5 Medium | 92.8% | $0.22 | 91 |
| Opus 5.5 High | 95.3% | $0.30 | 67 |
| Opus 5.5 Extra High (463-task subset) | 96.5% | $0.75 | 27 |

Source: [Anthropic, Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).

**Other data points:**
- FrontierCode v1.1: Opus 5.5 Medium scored 54.6% for $0.80, above Sonnet 5.5's best of 52.1% (Extra High) for $1.59 ([claudefa.st](https://claudefa.st/blog/models/claude-sonnet-vs-opus)).
- Composer 2.5 and Grok 4.7: no implementation benchmark publishes cost by effort. Composer 2.5 scores 79.6% on SWE-bench Verified in Vals AI's harness ([Benchmark Registry](https://benchmarkregistry.org/models/50004)). On CursorBench 4.0's harder tasks, Composer 2.5 scored 27.7% at $0.68 per task, against 43.9% for Grok 4.7 High ([Stackness](https://stackness.dev/blog/composer-2-5-vs-grok-4-7-vs-opus-5-5-in-cursor-which-slot-each-model-keeps-priced-per-task)).

**Takeaway:** for scoped work, Sonnet 5.5 High is cheapest per solved task. For hard multi-file work, Opus 5.5 Medium wins; Sonnet beats it only by spending about 48% more. Keep bulk volume on included models, because external bulk work at $1.41 to $2.94 per task empties $20 in 7 to 14 tasks.

### 4.4 Debugging / code review

**Bug Hunt Bench** (105 planted bugs in two production TypeScript repos, graded blind, run in each vendor's own CLI rather than Cursor; updated 2026-11-25):

| Model + effort | Bugs fixed (of 105) | Cost per full run | $ per fixed bug | Fixes per $20 |
|---|---|---|---|---|
| Grok 4.7 Medium (included) | 26.7 | $16.76 (floor) | $0.63 | pool |
| Grok 4.7 High (included) | 19.3 | $12.29 (floor) | $0.64 | pool |
| Grok 4.7 Extra High (included) | 29.0 | $22.96 (floor) | $0.79 | pool |
| Grok 4.6 Extra High (included) | 28.7 | $18.60 (floor) | $0.65 | pool |
| Sonnet 5.5 Medium | 23.3 | $11.11 | $0.48 | 41.9 |
| Sonnet 5.5 High | 34.3 | $19.85 | $0.58 | 34.6 |
| Sonnet 5.5 Extra High | 36.0 | $42.86 | $1.19 | 16.8 |
| Sonnet 5.5 Max | 51.3 | $154.03 | $3.00 | 6.7 |
| Opus 5.5 Low | 22.3 | $8.34 | $0.37 | 53.5 |
| Opus 5.5 Medium | 30.3 | $15.68 | $0.52 | 38.6 |
| Opus 5.5 High | 31.7 | $22.25 | $0.70 | 28.5 |
| Opus 5.5 Extra High | 36.0 | $34.98 | $0.97 | 20.6 |
| Opus 5.5 Max | 41.7 | $58.53 | $1.40 | 14.2 |
| Gemini 4 Neon Low | 29.7 | $4.36 | $0.15 | 136.2 |
| Gemini 4 Neon Medium | 48.3 | $11.10 | $0.23 | 87.0 |
| Gemini 4 Neon High | 56.0 | $20.33 | $0.36 | 55.1 |
| Gemini 4 Neon Extra High | 61.0 | $34.42 | $0.56 | 35.4 |
| Gemini 4 Hydrogen Medium | 24.7 | $2.10 | $0.09 | 235.2 |
| Gemini 4 Hydrogen High | 28.3 | $4.42 | $0.16 | 128.1 |
| Gemini 4 Hydrogen Extra High | 32.7 | $7.07 | $0.22 | 92.5 |
| Gemini 4 Carbon Low (2026-12-01 price) | 46.0 | $15.34 (derived) | $0.33 | 60.0 |
| Gemini 4 Carbon Medium (2026-12-01 price) | 56.0 | $49.90 (derived) | $0.89 | 22.4 |
| Muse Wonder Max | 31.7 | $27.87 | $0.88 | 22.7 |
| Haiku 5.5 Max | 21.5 | $5.83 | $0.27 | 73.8 |

Source: [Bug Hunt Bench](https://github.com/phuryn/bug-hunt-bench) (read 2026-12-01). Grok costs are reconstructed lower bounds ("floor"). Gemini 4 Neon was re-run on 2026-11-25 and replaces the 2026-11-19 figures. Carbon was run at its introductory price ($7.67 and $24.95); the costs shown are doubled for the 2026-12-01 price. Fixes per $20 = 20 ÷ cost per run × bugs fixed.

### 4.5 Quick edits

No benchmark measures small single-file edits with cost data. Composer 2.5 is the cheapest included model ($0.50 input / $2.50 output per million tokens at list) ([Cursor Docs](https://cursor.com/docs/models)).

### 4.6 Long-context refactors

No cost, token, or effort data is published for this category.

| Model | AA-LCR | ProgramBench (long-context coding) | Context in Cursor |
|---|---|---|---|
| Claude Opus 5.5 | 84.7% | 91.2% | up to 1M, same per-token rate |
| Claude Sonnet 5.5 | 82.7% | 79.7% | up to 1M, same per-token rate |
| Grok 4.6 (included) | 81.0% | n/a | n/a |
| Muse Wonder | 80.7% | n/a | 1M (Meta) |
| Gemini 4 Carbon | 79.3% (read 2026-11-20; not listed on 2026-12-01) | n/a | n/a |
| Grok 4.7 (included) | 76.7% | n/a | 256k; up to 500k at 2x |
| Composer 2.5 (included) | n/a | n/a | 200k |

Grok 4.6 scores higher than Grok 4.7 on AA-LCR, but AA-LCR is document reasoning, not coding, and Grok 4.6 trails Grok 4.7 on CursorBench 4.1 at every effort. Grok 4.7 stays the default; Grok 4.6 is a reasonable included fallback for read-heavy analysis of large codebases.

Sources: [AA-LCR via llmbenchmark.ai](https://llmbenchmark.ai/benchmarks/aa-long-context-reasoning) (read 2026-12-01); Muse Wonder context from [Meta](https://dev.meta.ai/models/muse-wonder); ProgramBench from Anthropic's Sonnet 5.5 launch via [claudefa.st](https://claudefa.st/blog/models/claude-sonnet-vs-opus); Composer context via [Stackness](https://stackness.dev/blog/composer-2-5-vs-grok-4-7-vs-opus-5-5-in-cursor-which-slot-each-model-keeps-priced-per-task).

## 5. Opus 5.5 Medium vs Sonnet 5.5

**Verdict: the evidence partly supports Opus 5.5 Medium as the sweet spot.**

- **Supports it:** for mid-to-high quality work, Opus 5.5 Medium matches Sonnet 5.5 Extra High for less.
  - CursorBench 4.1: 50.0% for $2.85 and 39.7k tokens, against 49.9% for $3.13 and 112k tokens.
  - Terminal-Bench 4.0: 57.6% for $2.94; Sonnet needs Extra High (61.5%, $4.34) to beat it.
  - FrontierCode: 54.6% for $0.80, against Sonnet's best of 52.1% for $1.59.
  - AA Index: 51 for $1.34, against 52 for $2.01.
- **Contradicts it:** for scoped implementation and bug-fixing, Sonnet 5.5 High is as good or better for less.
  - SWE-bench Pro subset: Sonnet High solves 87.6% at $0.11 per solved task, equal to Opus Low.
  - Bug Hunt Bench: Sonnet High fixes 34.3 bugs for $19.85, against Opus Medium's 30.3 for $15.68 and Opus High's 31.7 for $22.25.
- **Untestable for UI:** the UI leaderboards publish no cost or effort data.
- **Bigger finding:** on the two benchmarks that include it, Gemini 4 Neon Medium beats both Claude models for about the same money. Its Bug Hunt Bench re-run (2026-11-25) confirmed it (48.3 bugs for $11.10, up from 47.7 for $12.84).

## 6. Full CursorBench 4.1 table (model × effort)

| Model | Effort | Score | $/task | Tokens/task | $ per solved | Tasks per $20 |
|---|---|---|---|---|---|---|
| Grok 4.7 (included) | Low | 31.5% | $2.73 | 14,493 | $8.67 | pool |
| Grok 4.7 (included) | Medium | 42.5% | $5.52 | 41,173 | $12.99 | pool |
| Grok 4.7 (included) | High | 46.0% | $6.88 | 65,850 | $14.96 | pool |
| Grok 4.7 (included) | Extra High | 48.6% | $10.19 | 90,268 | $20.97 | pool |
| Grok 4.6 (included) | Low | 33.1% | $1.76 | 16,863 | $5.32 | pool |
| Grok 4.6 (included) | Medium | 38.9% | $2.59 | 26,374 | $6.66 | pool |
| Grok 4.6 (included) | High | 41.3% | $4.28 | 46,330 | $10.36 | pool |
| Grok 4.6 (included) | Extra High | 44.3% | $5.26 | 58,554 | $11.87 | pool |
| Sonnet 5.5 | Low | 31.8% | $0.44 | 13,798 | $1.38 | 45.5 |
| Sonnet 5.5 | Medium | 34.3% | $0.63 | 19,144 | $1.84 | 31.7 |
| Sonnet 5.5 | High | 43.8% | $1.41 | 43,088 | $3.22 | 14.2 |
| Sonnet 5.5 | Extra High | 49.9% | $3.13 | 112,299 | $6.27 | 6.4 |
| Sonnet 5.5 | Max | 54.4% | $8.63 | 342,273 | $15.86 | 2.3 |
| Opus 5.5 | Low | 42.7% | $1.43 | 19,497 | $3.35 | 14.0 |
| Opus 5.5 | Medium | 50.0% | $2.85 | 39,736 | $5.70 | 7.0 |
| Opus 5.5 | High | 54.5% | $3.87 | 56,162 | $7.10 | 5.2 |
| Opus 5.5 | Extra High | 56.7% | $6.54 | 104,901 | $11.53 | 3.1 |
| Opus 5.5 | Max | 58.1% | $11.88 | 213,070 | $20.45 | 1.7 |
| Gemini 4 Neon | Low | 45.5% | $1.26 | 19,580 | $2.77 | 15.9 |
| Gemini 4 Neon | Medium | 57.7% | $3.07 | 47,059 | $5.32 | 6.5 |
| Gemini 4 Neon | High | 63.7% | $6.54 | 88,596 | $10.27 | 3.1 |
| Gemini 4 Neon | Extra High | 65.4% | $10.67 | 136,273 | $16.31 | 1.9 |
| Gemini 4 Hydrogen | Low | 23.9% | $0.28 | 10,497 | $1.17 | 71.4 |
| Gemini 4 Hydrogen | Medium | 46.4% | $1.28 | 43,606 | $2.76 | 15.6 |
| Gemini 4 Hydrogen | High | 57.3% | $4.57 | 113,807 | $7.98 | 4.4 |
| Gemini 4 Hydrogen | Extra High | 61.4% | $8.09 | 205,981 | $13.18 | 2.5 |
| Gemini 4 Carbon (2026-12-01 price, derived) | Low | 55.0% | $17.28 | 48,526 | $31.42 | 1.2 |
| Gemini 4 Carbon (2026-12-01 price, derived) | Medium | 60.4% | $14.44 | 103,189 | $23.91 | 1.4 |
| Gemini 4 Carbon (2026-12-01 price, derived) | High | 61.5% | $17.04 | 114,518 | $27.71 | 1.2 |
| Gemini 4 Argon (2026-12-01 price, derived) | Low | 47.9% | $15.92 | 40,541 | $33.24 | 1.3 |
| Gemini 4 Argon (2026-12-01 price, derived) | Medium | 55.8% | $15.28 | 128,231 | $27.38 | 1.3 |
| Gemini 4 Argon (2026-12-01 price, derived) | High | 56.5% | $18.28 | 135,038 | $32.35 | 1.1 |
| Haiku 5.5 | Low | 27.8% | $0.08 | 23,673 | $0.29 | 250.0 |
| Haiku 5.5 | Medium | 34.2% | $0.17 | 43,441 | $0.50 | 117.6 |
| Haiku 5.5 | High | 37.5% | $0.31 | 77,196 | $0.83 | 64.5 |
| Haiku 5.5 | Extra High | 45.2% | $0.56 | 149,314 | $1.24 | 35.7 |
| Haiku 5.5 | Max | 48.4% | $1.14 | 344,890 | $2.36 | 17.5 |
| Fable 5.2 | Low | 53.4% | $4.26 | 40,384 | $7.98 | 4.7 |
| Fable 5.2 | Medium | 54.2% | $5.01 | 47,678 | $9.24 | 4.0 |
| Fable 5.2 | High | 56.5% | $10.51 | 108,213 | $18.60 | 1.9 |
| Fable 5.2 | Extra High | 58.8% | $17.84 | 194,918 | $30.34 | 1.1 |
| Fable 5.2 | Max | 61.3% | $48.11 | 541,003 | $78.48 | 0.4 |
| GPT-5.6 Sol (no longer priced in Cursor) | Medium | 28.7% | $1.97 | 10,554 | $6.86 | 10.2 |
| GPT-5.6 Sol (no longer priced in Cursor) | High | 33.2% | $3.00 | 16,319 | $9.04 | 6.7 |
| GPT-5.6 Sol (no longer priced in Cursor) | Max | 40.9% | $7.60 | 40,466 | $18.58 | 2.6 |

Source: [CursorBench 4.1](https://cursor.com/cursorbench), re-read 2026-12-01. Carbon and Argon costs are 2x the published figures because all of their rates doubled on 2026-12-01 while token use is unchanged (published, introductory-price costs: Carbon $8.64 / $7.22 / $8.52; Argon $7.96 / $7.64 / $9.14). Composer 2.5 is not on 4.1; on 4.0 it scored 27.7% at $0.68 per task. Unverified: Grok 4.7's cost per task looks high for its token counts, so treat its dollar figures as approximate.

## 7. Per-token list prices in Cursor (per million tokens)

| Model | Input | Cache read | Output | Billed from |
|---|---|---|---|---|
| Composer 2.5 | $0.50 | $0.20 | $2.50 | included pool (Fast: $3 / $15) |
| Grok 4.7 | $2 | $0.50 | $6 | included pool (Fast: $4 / $12; above 256k input: $4 / $12, Fast $6 / $18) |
| Grok 4.6 | $2 | $0.50 | $6 | included pool (Fast: $4 / $12) |
| Grok 4.5 | $2 | $0.50 | $6 | included pool (Fast: $4 / $18) |
| Claude Haiku 5.5 | $0.10 | $0.01 | $0.50 | external (5x above 100k input) |
| Claude Sonnet 5.5 | $2 | $0.10 | $10 | external |
| Claude Opus 5.5 | $4 | $0.20 | $20 | external |
| Claude Fable 5.2 | $8 | $0.20 | $40 | external |
| Gemini 4 Neon | $3 | $0.15 | $15 | external |
| Gemini 4 Hydrogen | $1.50 | $0.075 | $7.50 | external |
| Gemini 4 Carbon | $4 (was $2 through 2026-11-30) | $0.20 | $20 | external |
| Gemini 4 Argon | $4 (was $2 through 2026-11-30) | $0.20 | $20 | external |
| Gemini 3.8 Flash | $0.75 (doubles to $1.50 on 2027-01-01) | $0.075 | $3.75 (to $7.50) | external |
| Muse Wonder (Meta) | $4 | $0.20 | $20 | external |

Sources: [Cursor / Grok Build Docs, Models & Pricing](https://cursor.com/docs/models) (same page at [docs.grok.com](https://docs.grok.com/build/agents-window/models-and-pricing)), read 2026-12-01. On that date the docs still showed Carbon and Argon at $2 / $0.10 / $10; Cursor bills third-party models at API list price, and Google's list price rose on 2026-12-01 ([Google AI Studio pricing](https://aistudio.google.com/docs/pricing), [Gemini 4 Carbon guide](https://aistudio.google.com/learn/gemini-4-carbon-developer-guide)), so this guide uses the new rate. Gemini 3.8 Flash change: [Omplify](https://omplify.com.au/articles/gemini-api-price-rise-december-january), citing Google's pricing page.

OpenAI models: GPT-5.6 Sol, Terra, and Luna were not in the docs' current or "older models" price lists on 2026-12-01. OpenAI's announced access ran through 2026-11-25 ([Cursor forum](https://forum.cursor.com/t/i-heard-openai-is-about-to-cut-off-gpt-access-for-cursor-is-this-true/169876?page=2), [OpenAI](https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/)), and no newer date has been posted. Don't depend on them; their rows are kept for reference only.

## 8. Caveats

- Benchmarks run in different harnesses: Cursor's agent (CursorBench), Claude Code (Anthropic's charts), and each vendor's CLI (Bug Hunt Bench). Results inside Cursor may differ.
- Score differences of a point or two are within noise.
- CursorBench is run by Cursor, which co-trains Grok; it still ranks Grok below Claude and Gemini.
- Gemini 4 Neon launched 2026-11-18, and its evidence is limited to CursorBench 4.1, Bug Hunt Bench, and the UI arenas.
- Composer 2.5 is built on Moonshot's Kimi K2.5. Cursor told a House inquiry (2026-11-20) it may phase out Chinese-origin open-weight models but set no date ([CNBC](https://www.cnbc.com/2026/11/20/cursor-chinese-ai-models-geopolitical-risk.html)). If Composer 2.5 is withdrawn, use Grok 4.6 Medium for quick edits until this guide is updated (CursorBench 4.1: 38.9% at $2.59, better and cheaper than Grok 4.7 Low at 31.5% and $2.73).
- Grok 4.8 and Composer 3 are not released as of 2026-12-01 ([Enjoy Agentic Industries](https://enjoy.dev/blog/grok-4-8/), [TodayAI](https://todayai.tech/articles/where-is-cursor-composer-3)). Re-run this review when either ships.
- Cursor does not publish the size of the included pool.
