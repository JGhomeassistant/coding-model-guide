# Coding Model Guide for Cursor (Grok Build) Agents

- **Last reviewed:** 2026-12-20
- **Next review:** 2027-01-19 (monthly, on the 19th). Re-check sooner if Grok 4.8 or a new Composer ships (Grok 4.8 was teased on 2026-12-17 for "next week," with Grok 4.9 in January), Gemini 3.8 Flash's price doubles (2027-01-01), Cursor phases out Composer 2.5's Kimi base, or the external allowance runs out early.
- **Applies to:** every coding agent working in Cursor, both cloud agents and the IDE. Cursor was renamed **Grok Build** on 2026-11-30 ([announcement](https://grok.com/news/cursor-is-now-grok-build)); the app, agents, and third-party models work as before, and this guide uses both names. From 2026-12-07, tag `@Build` instead of `@Cursor` in Slack, GitHub, and similar apps.
- **Precedence:** this guide overrides any model table in a plan, spec, or AGENTS.md. If they conflict, follow this guide and flag the conflict to the owner.

---

## 1. Hard rules (read first)

1. **Use included models by default.** Composer 2.5 and Grok 4.7 (also Grok 4.6 and 4.5) draw from the plan's included-models pool. Third-party models (OpenAI, Anthropic, Google, Meta) bill a small, limited external allowance at API list price.
2. **Run at standard speed.** Do not use Fast mode unless the owner asks for speed. Grok 4.7 Fast and GPT-6.x Fast cost 2x standard rates, and Composer 2.5 Fast costs 6x on input.
3. **Set the model and effort explicitly on every launch, then verify them.** After launching, confirm in the run details that the agent is on the intended model and effort. Per the docs, custom subagents inherit the parent's model unless their `model` field says otherwise, while built-in subagents (Explore, Bash, Browser) pick their own model ([Grok Help, Available models](https://grok.com/help/models-and-usage/available-models)). Report any mismatch to the owner.
4. **Every external-model escalation needs the owner's OK for that specific task.** State the model, the effort, the reason, and the estimated cost using the per-task figures below.
5. **Never run Sonnet 5.5 above High.** At matched quality, GPT-6.2 Sol, GPT-6.3 Astra Medium, or Opus 5.5 Medium costs the same or less.
6. **Never use Extra High (xhigh) or Max effort on an external model, or any Fable model, without a specific OK from the owner.**
7. **Never name an external model for a subagent unless it is approved.** Named third-party subagents bill the external allowance even when the parent runs on an included model.
8. **Compare models by measured cost per completed task at matched quality.** Never compare by per-token price or by effort label; effort levels are calibrated differently for each model.
9. **Keep long-context work under 256k input on Grok 4.7 (and under 272k on GPT-6.x).** Grok 4.7 bills 2x above 256k; GPT-6.x bills 2x input/cache and 1.5x output above 272k. Split refactors into chunks, or escalate to a flat-rate 1M model (Opus 5.5 Medium or Gemini Helium).
10. **Report spend.** Tell the owner when a run is unusually long or costly, or when the external allowance is draining early in the cycle.
11. **Do not use Gemini 4 Carbon or Gemini 4 Argon** without a specific OK. At their $4 / $20 rate (effective 2026-12-01), they cost roughly 3 to 9 times more per task than GPT-6.3 Astra, GPT-6.2 Sol, Gemini Helium, or Gemini 4 Neon settings that match or beat their scores.
12. **Note data residency on Meta models.** Muse Ember 1.1 and Muse Wonder have `US data residency: No` in Grok Build's docs. Do not use them on repos that require US data residency.

## 2. Defaults by category

| Category | Default (included) | Escalate to (owner OK per task) | When to escalate | Gap vs default |
|---|---|---|---|---|
| Planning / architecture | Grok 4.7 **Extra High** | **GPT-6.3 Astra Medium** (hardest bets: **GPT-6.3 Astra High**; non-OpenAI fallback: Gemini 4 Neon **Medium**) | New architecture, unfamiliar codebase, decisions costly to reverse | Astra Medium +7.9 pts at $1.86/task (10.8 tasks/$20); Astra High +13.5 pts at $4.27/task on CursorBench 4.1 |
| GUI / front-end design | Grok 4.7 **High** (UI inside an existing design system) | **GPT-6.3 Astra Medium** (visual-taste fallback: Opus 5.5 **Medium**) | New visual design, landing pages, anything judged on looks | Very large: GPT-6.3 Astra leads Grok 4.7 by +302 Elo (WebDev) and Opus 5.5 by +123 Elo; Opus 5.5 leads Grok 4.7 by +179 Elo (WebDev) and +87 Elo (Design Arena) |
| Bulk implementation | Composer 2.5 (standard speed) for scoped work; Grok 4.7 **High** for ambiguous multi-file work | Scoped retries: **GPT-6.2 Sol High**. Hard multi-file: **GPT-6.3 Astra Medium** (Anthropic fallback: Opus 5.5 **Medium**) | Only after two failed attempts on included models | Large: GPT-6.2 Sol High hits 53.0% at $1.06/task (18.9 tasks/$20); GPT-6.3 Astra Medium hits 56.5% at $1.86/task (10.8 tasks/$20) |
| Debugging / code review | Grok 4.7 **Extra High** | **GPT-6.2 Sol High** (deepest hunts: **GPT-6.3 Astra High**; non-OpenAI fallback: Gemini 4 Neon **Medium**) | Bug still open after two tries; pre-merge review of important PRs | Very large: GPT-6.2 Sol High fixes +20.7 more bugs for $4.14 (240 fixes/$20); GPT-6.3 Astra High fixes +30.7 more for $19.32 (Bug Hunt Bench) |
| Quick edits / small tasks | Composer 2.5 (standard speed) | None | Not applicable | Not measured |
| Long-context refactors | Grok 4.7 **High**, chunks under 256k | Opus 5.5 **Medium** (1M context, no surcharge; watch: Gemini Helium **High** once long-context benchmarks land) | Only when one pass truly needs more than 256k | Moderate: 76.7% vs 84.7% on AA-LCR; GPT-6.x adds a 2x input / 1.5x output surcharge above 272k |

**What changed on 2026-12-20:** Included defaults are unchanged (Grok 4.8 and Composer 3 have not shipped yet). OpenAI and SpaceX restored the GPT-6 family to Grok Build on 2026-12-02, and OpenAI launched GPT-6.3 Astra on 2026-12-11. Together with GPT-6.2 Sol, they beat prior Claude and Gemini escalations on cost per solved task in four categories (planning, UI, bulk implementation, and debugging). Long-context escalation stays on Opus 5.5 Medium because GPT-6.x carries a 2x/1.5x surcharge above 272k. See `CHANGELOG.md` for full details.

Composer 2.5 has no effort setting, only standard and Fast speeds.

## 3. How cost is counted

- **Effective dollars:** the tokens a model actually used per task, times list price (cache included), as the benchmarks report. A model that is cheap per token but burns many more tokens shows its true, higher cost here.
- **Tasks per $20:** $20 divided by cost per task. This shows how fast the external allowance burns, and applies only to third-party models.
- **Included models** (Grok 4.7, Grok 4.6, Grok 4.5, Composer 2.5) cost $0 of the external allowance. Their dollar figures are list-price equivalents that apply only once the included pool runs out. Cursor does not publish the pool's size. (On The X Subscription plans the pool refreshes weekly; legacy Pro-style plans keep two monthly pools.)
- **$ per solved task** (cost divided by score) favors cheap low-effort settings that solve less, so compare at matched score as well.

## 4. Evidence by category

### 4.1 Planning / architecture

No benchmark isolates planning with cost data. The primary proxy is CursorBench 4.1 (ambiguous, multi-file tasks from real Cursor sessions, including planning problems).

| Model + effort | CursorBench 4.1 | $/task | Tokens/task | $ per solved | Tasks per $20 |
|---|---|---|---|---|---|
| Grok 4.7 High (included) | 46.0% | $6.88 | 65,850 | $14.96 | pool |
| Grok 4.7 Extra High (included) | 48.6% | $10.19 | 90,268 | $20.97 | pool |
| GPT-6.3 Astra Medium | 56.5% | $1.86 | 7,355 | $3.29 | 10.8 |
| GPT-6.3 Astra High | 62.1% | $4.27 | 15,757 | $6.88 | 4.7 |
| GPT-6.3 Astra Extra High | 64.4% | $6.49 | 22,159 | $10.08 | 3.1 |
| GPT-6.3 Astra Max | 67.7% | $11.36 | 57,249 | $16.78 | 1.8 |
| GPT-6.2 Sol Medium | 50.5% | $0.79 | 14,394 | $1.56 | 25.3 |
| GPT-6.2 Sol High | 53.0% | $1.06 | 20,196 | $2.00 | 18.9 |
| GPT-6.2 Sol Max | 57.3% | $1.67 | 37,923 | $2.91 | 12.0 |
| Gemini Helium High | 54.7% | $2.04 | 56,819 | $3.73 | 9.8 |
| Gemini Helium Extra High | 57.4% | $2.01 | 78,188 | $3.50 | 10.0 |
| Gemini 4 Neon Medium | 57.7% | $3.07 | 47,059 | $5.32 | 6.5 |
| Gemini 4 Neon High | 63.7% | $6.54 | 88,596 | $10.27 | 3.1 |
| Opus 5.5 Medium | 50.0% | $2.85 | 39,736 | $5.70 | 7.0 |
| Opus 5.5 High | 54.5% | $3.87 | 56,162 | $7.10 | 5.2 |
| Sonnet 5.5 High | 43.8% | $1.41 | 43,088 | $3.22 | 14.2 |
| Sonnet 5.5 Extra High | 49.9% | $3.13 | 112,299 | $6.27 | 6.4 |
| Gemini 4 Carbon Medium (2026-12-01 price) | 60.4% | $14.44 | 103,189 | $23.91 | 1.4 |

Sources: [CursorBench 4.1](https://cursor.com/cursorbench) (read 2026-12-20; 95 model × effort entries). Carbon's cost is derived at 2x its published $7.22 introductory-price run because all Carbon rates doubled on 2026-12-01.

**Takeaway:** GPT-6.3 Astra Medium (56.5%, $1.86/task, 10.8 tasks/$20) lands within noise of Gemini 4 Neon Medium (57.7%, $3.07/task) while costing 39% less, and beats Opus 5.5 Medium (50.0%, $2.85/task) by +6.5 pts for 35% less. When you need a higher ceiling, GPT-6.3 Astra High (62.1%, $4.27/task) beats Neon Medium by +4.4 pts and costs 35% less than Neon High ($6.54).

### 4.2 GUI / front-end design

No UI benchmark publishes tokens, cost per task, or effort level, so cost per task is inferred from CursorBench 4.1.

| Model | LMArena WebDev Elo | Design Arena UI Elo | Gap vs Grok 4.7 (WebDev / Design) | Output $/M |
|---|---|---|---|---|
| GPT-6.3 Astra | 1942 | n/a (new Dec 11) | +302 / n/a | $40 |
| Claude Opus 5.5 | 1819 | 1358 | +179 / +87 | $20 |
| Claude Fable 5.2 | 1818 | 1387 | +178 / +116 | $40 |
| GPT-6.2 Astra | 1777 | 1324 | +137 / +53 | $40 |
| Claude Sonnet 5.5 | 1771 | 1367 | +131 / +96 | $10 |
| Gemini 4 Neon | 1759 | 1352 | +119 / +81 | $15 |
| Gemini 4 Carbon | 1757 | 1367 | +117 / +96 | $20 |
| Gemini Helium | 1755 | n/a (new Dec 18) | +115 / n/a | $7.50 |
| GPT-6.2 Sol | 1755 | 1339 | +115 / +68 | $10 |
| Gemini 4 Hydrogen | 1698 | 1319 | +58 / +48 | $7.50 |
| Muse Ember 1.1 | 1652 | n/a (Ember 1.0: 1297) | +12 / n/a | $0.35 |
| Muse Wonder | 1643 | 1347 | +3 / +76 | $20 |
| Grok 4.7 (included) | 1640 | 1271 | baseline | $6 |
| Grok 4.6 (included) | 1619 | 1271 | -21 / 0 | $6 |
| Claude Haiku 5.5 | 1595 | 1257 | -45 / -14 | $0.50 |

Sources: [LMArena WebDev](https://arena.ai/leaderboard/code/webdev) via [llmbenchmark.ai](https://llmbenchmark.ai/benchmarks/lmarena-webdev); [Design Arena](https://llmbenchmark.ai/benchmarks/design-arena-ui) (both read 2026-12-20).

**Takeaway:** GPT-6.3 Astra jumped to #1 on WebDev Arena at 1942 Elo (+123 Elo over Opus 5.5, +302 over Grok 4.7) and runs at $1.86/task on Medium in CursorBench—making it both stronger and cheaper per task than Opus 5.5 Medium ($2.85/task). Because GPT-6.3 Astra does not yet have a Design Arena score, keep Opus 5.5 Medium as the fallback for pure visual-taste / branding polish until Design Arena publishes Astra results.

### 4.3 Bulk implementation

**CursorBench 4.1 (Cursor's own harness, multi-file implementation):**

| Model + effort | Score | $/task | Tokens/task | $ per solved | Tasks per $20 |
|---|---|---|---|---|---|
| Grok 4.7 High (included) | 46.0% | $6.88 | 65,850 | $14.96 | pool |
| Muse Ember 1.1 High (US residency: No) | 45.8% | $0.04 | 36,704 | $0.09 | 500.0 |
| Muse Ember 1.1 Max (US residency: No) | 47.1% | $0.06 | 54,930 | $0.13 | 333.3 |
| GPT-6.1 Terra High | 46.7% | $0.55 | 16,969 | $1.18 | 36.4 |
| GPT-6.2 Sol Medium | 50.5% | $0.79 | 14,394 | $1.56 | 25.3 |
| GPT-6.2 Sol High | 53.0% | $1.06 | 20,196 | $2.00 | 18.9 |
| GPT-6.2 Sol Extra High | 53.8% | $1.23 | 24,471 | $2.29 | 16.3 |
| Sonnet 5.5 High | 43.8% | $1.41 | 43,088 | $3.22 | 14.2 |
| GPT-6.3 Astra Medium | 56.5% | $1.86 | 7,355 | $3.29 | 10.8 |
| Gemini Helium High | 54.7% | $2.04 | 56,819 | $3.73 | 9.8 |
| Opus 5.5 Medium | 50.0% | $2.85 | 39,736 | $5.70 | 7.0 |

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

**Other December 2026 data points:**
- **Terminal-Bench 4.1:** OpenAI reports GPT-6.3 Astra at 67.3% at $4.40/task ([MarkTechPost](https://www.marktechpost.com/2026/12/12/openai-gpt-6-3-astra-release/)); Google's launch table reports Gemini Helium at 60.0% (cheating-adjusted) vs 63.9% for Sonnet 5.5 ([OfficeChai](https://officechai.com/ai/gemini-helium-benchmarks/)); Meta reports Muse Ember 1.1 at 54.0 on Terminal-Bench 4.1-AA ([MarkTechPost](https://www.marktechpost.com/2026/12/09/meta-muse-ember-1-1-release/)).
- **Composer 2.5 and Grok 4.7:** Composer 2.5 scores 79.6% on SWE-bench Verified in Vals AI's harness ([Benchmark Registry](https://benchmarkregistry.org/models/50004)). On CursorBench 4.0's harder tasks, Composer 2.5 scored 27.7% at $0.68/task vs 43.9% for Grok 4.7 High ([Stackness](https://stackness.dev/blog/composer-2-5-vs-grok-4-7-vs-opus-5-5-in-cursor-which-slot-each-model-keeps-priced-per-task)).

**Takeaway:** Keep bulk volume on included models (Composer 2.5 / Grok 4.7 High). When an escalation is needed, **GPT-6.2 Sol High** (53.0% at $1.06/task, 18.9 tasks/$20) beats Sonnet 5.5 High (43.8% at $1.41) by +9.2 pts for 25% less, and beats Opus 5.5 Medium (50.0% at $2.85) for 63% less. For the hardest ambiguous multi-file work, **GPT-6.3 Astra Medium** (56.5% at $1.86/task, 10.8 tasks/$20) is the clear leader. If the included pool is ever exhausted on non-US-residency repos, **Muse Ember 1.1 High** ($0.04/task, 500 tasks/$20) matches Grok 4.7 High (45.8% vs 46.0%) at pennies per task.

### 4.4 Debugging / code review

**Bug Hunt Bench** (105 planted bugs in two production TypeScript repos, graded blind, run in each vendor's own CLI rather than Cursor; read 2026-12-20):

| Model + effort | Bugs fixed (of 105) | Cost per full run | $ per fixed bug | Fixes per $20 |
|---|---|---|---|---|
| Grok 4.7 Medium (included) | 26.7 | $16.76 (floor) | $0.63 | pool |
| Grok 4.7 High (included) | 19.3 | $12.29 (floor) | $0.64 | pool |
| Grok 4.7 Extra High (included) | 29.0 | $22.96 (floor) | $0.79 | pool |
| Grok 4.6 Extra High (included) | 28.7 | $18.60 (floor) | $0.65 | pool |
| GPT-6.2 Sol Medium | 45.7 | $3.22 | $0.07 | 283.9 |
| GPT-6.2 Sol High | 49.7 | $4.14 | $0.08 | 240.1 |
| GPT-6.2 Sol Extra High | 49.0 | $3.89 | $0.08 | 251.9 |
| GPT-6.2 Sol Max | 54.7 | $7.00 | $0.13 | 156.3 |
| GPT-6.3 Astra Low | 50.3 | $8.23 | $0.16 | 122.2 |
| GPT-6.3 Astra Medium | 52.0 | $11.10 | $0.21 | 93.7 |
| GPT-6.3 Astra High | 59.7 | $19.32 | $0.32 | 61.8 |
| GPT-6.3 Astra Extra High | 63.3 | $23.27 | $0.37 | 54.4 |
| GPT-6.3 Astra Max | 64.7 | $27.16 | $0.42 | 47.6 |
| Gemini 4 Neon Low | 29.7 | $5.03 | $0.17 | 118.1 |
| Gemini 4 Neon Medium (re-run 2026-12-01) | 44.0 | $11.26 | $0.26 | 78.2 |
| Gemini 4 Neon High (re-run 2026-12-02) | 57.6 | $31.71 | $0.55 | 36.3 |
| Gemini 4 Neon Extra High (re-run 2026-12-02) | 60.4 | $34.13 | $0.57 | 35.4 |
| Gemini 4 Hydrogen High | 28.3 | $4.42 | $0.16 | 128.1 |
| Gemini 4 Hydrogen Extra High | 32.7 | $7.07 | $0.22 | 92.5 |
| Muse Ember 1.1 High (US residency: No) | 34.2 | $0.42 | $0.01 | 1628.6 |
| Muse Ember 1.1 Max (US residency: No) | 34.8 | $0.54 | $0.02 | 1288.9 |
| Sonnet 5.5 Medium | 23.3 | $11.11 | $0.48 | 41.9 |
| Sonnet 5.5 High | 34.3 | $19.85 | $0.58 | 34.6 |
| Sonnet 5.5 Extra High | 36.0 | $42.86 | $1.19 | 16.8 |
| Opus 5.5 Medium | 30.3 | $15.68 | $0.52 | 38.6 |
| Opus 5.5 High | 31.7 | $22.25 | $0.70 | 28.5 |
| Opus 5.5 Extra High | 36.0 | $34.98 | $0.97 | 20.6 |
| Gemini 4 Carbon Low (2026-12-01 price) | 46.0 | $15.34 (derived) | $0.33 | 60.0 |
| Gemini 4 Carbon Medium (2026-12-01 price) | 56.0 | $49.90 (derived) | $0.89 | 22.4 |
| Haiku 5.5 Max | 21.5 | $5.83 | $0.27 | 73.8 |

Source: [Bug Hunt Bench](https://github.com/phuryn/bug-hunt-bench) (read 2026-12-20). Grok costs are reconstructed lower bounds ("floor"). Gemini 4 Neon was re-run on 2026-12-01/02 (Medium dropped from 48.3 to 44.0 bugs). Carbon was run at its introductory price ($7.67 and $24.95); the costs shown are doubled for the 2026-12-01 price. Gemini Helium is not yet benchmarked. Fixes per $20 = 20 ÷ cost per run × bugs fixed.

**Takeaway:** **GPT-6.2 Sol High** (49.7 bugs for $4.14, 240.1 fixes/$20) dominates cost-for-quality: it fixes +5.7 more bugs than Gemini 4 Neon Medium (44.0 for $11.26) at 63% lower cost, and +15.4 more than Sonnet 5.5 High (34.3 for $19.85) at one-fifth the cost. For maximum bug-finding depth on critical PRs, **GPT-6.3 Astra High** (59.7 bugs for $19.32) beats Gemini 4 Neon High (57.6 for $31.71) by +2.1 bugs for 39% less.

### 4.5 Quick edits

No benchmark measures small single-file edits with cost data. Composer 2.5 is the cheapest included model ($0.50 input / $2.50 output per million tokens at list) ([Grok Build Docs](https://docs.grok.com/build/agents-window/models-and-pricing)).

### 4.6 Long-context refactors

No cost, token, or effort data is published for this category.

| Model | AA-LCR | ProgramBench (long-context coding) | Context in Grok Build |
|---|---|---|---|
| Claude Opus 5.5 | 84.7% | 91.2% | up to 1M, **no surcharge** |
| GPT-6.1 Sol | 84.0% | n/a | 272k; up to 1M at **2x input / 1.5x output** |
| Claude Fable 5.2 | 83.3% | n/a | up to 1M, no surcharge |
| GPT-6 Luna | 83.3% | n/a | 272k; up to 1M at 2x / 1.5x |
| Claude Sonnet 5.5 | 82.7% | 79.7% | up to 1M, **no surcharge** |
| GPT-6.1 Terra | 82.7% | n/a | 272k; up to 1M at 2x / 1.5x |
| Grok 4.6 (included) | 81.0% | n/a | standard |
| Muse Wonder | 80.7% | n/a | up to 1M, no surcharge (US residency: No) |
| Gemini 4 Argon | 79.7% | n/a | n/a |
| Grok 4.7 (included) | 76.7% | n/a | 256k; up to 500k at **2x** |
| Gemini Helium | n/a (new Dec 18) | n/a | up to 1M, **no surcharge** ($1.50/$7.50) |
| GPT-6.3 Astra / GPT-6.2 Sol | n/a | n/a | 272k; up to 1M at **2x input / 1.5x output** |
| Composer 2.5 (included) | n/a | n/a | 200k |

Sources: [AA-LCR via llmbenchmark.ai](https://llmbenchmark.ai/benchmarks/aa-long-context-reasoning) (read 2026-12-20); context surcharges from [Grok Build Models & Pricing](https://docs.grok.com/build/agents-window/models-and-pricing); ProgramBench via [claudefa.st](https://claudefa.st/blog/models/claude-sonnet-vs-opus); Composer context via [Stackness](https://stackness.dev/blog/composer-2-5-vs-grok-4-7-vs-opus-5-5-in-cursor-which-slot-each-model-keeps-priced-per-task).

**Takeaway:** **Opus 5.5 Medium** stays the long-context escalation because it pairs top verified long-context coding (91.2% ProgramBench, 84.7% AA-LCR) with flat 1M pricing. Both GPT-6.3 Astra and GPT-6.2 Sol trigger a 2x input/cache and 1.5x output surcharge above 272k. **Gemini Helium High** (1M flat-rate at $1.50/$7.50) is the main model to watch once AA-LCR / long-context coding benchmarks appear.

## 5. External escalation landscape: GPT-6.x vs Claude 5.5 vs Gemini 4 / Helium

- **OpenAI's December return reshaped the external tier.** On both CursorBench 4.1 and Bug Hunt Bench, **GPT-6.2 Sol High** ($1.06/task, 53.0% CB; $4.14/run, 49.7 bugs) and **GPT-6.3 Astra Medium** ($1.86/task, 56.5% CB; $11.10/run, 52.0 bugs) deliver higher scores at lower per-task cost than Sonnet 5.5, Opus 5.5, and Gemini 4 Neon.
- **Where Opus 5.5 Medium still wins:** long-context refactors over 272k (flat 1M rate, 91.2% ProgramBench) and as a verified Design Arena fallback (1358 Elo) until GPT-6.3 Astra is rated there.
- **Where Gemini Helium fits:** launched 2026-12-18/19 at $1.50/$7.50 with flat 1M context, it hits 54.7% ($2.04) on High and 57.4% ($2.01) on Extra High on CursorBench 4.1—nearly matching Gemini 4 Neon Medium (57.7% at $3.07) for 35% less. Once Bug Hunt Bench and AA-LCR scores land, it is the top non-OpenAI value contender.
- **Where Muse Ember 1.1 fits:** at $0.04–$0.06/task (45.8%–47.1% on CursorBench 4.1; 34.2 bugs for $0.42 on Bug Hunt Bench), it is an extraordinary budget overflow option if the included pool runs dry on repos that do not require US data residency. It does not beat Grok 4.7 Extra High (48.6%) on quality.

## 6. Full CursorBench 4.1 table (available Grok Build models × effort)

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
| GPT-6.3 Astra | Low | 44.5% | $0.71 | 2,948 | $1.60 | 28.2 |
| GPT-6.3 Astra | Medium | 56.5% | $1.86 | 7,355 | $3.29 | 10.8 |
| GPT-6.3 Astra | High | 62.1% | $4.27 | 15,757 | $6.88 | 4.7 |
| GPT-6.3 Astra | Extra High | 64.4% | $6.49 | 22,159 | $10.08 | 3.1 |
| GPT-6.3 Astra | Max | 67.7% | $11.36 | 57,249 | $16.78 | 1.8 |
| GPT-6.2 Astra | Low | 45.7% | $1.57 | 5,407 | $3.44 | 12.7 |
| GPT-6.2 Astra | Medium | 58.8% | $3.17 | 13,362 | $5.39 | 6.3 |
| GPT-6.2 Astra | High | 62.8% | $5.36 | 23,886 | $8.54 | 3.7 |
| GPT-6.2 Astra | Extra High | 63.1% | $6.44 | 30,190 | $10.21 | 3.1 |
| GPT-6.2 Astra | Max | 65.2% | $8.12 | 44,536 | $12.45 | 2.5 |
| GPT-6.2 Sol | Low | 38.4% | $0.36 | 5,498 | $0.94 | 55.6 |
| GPT-6.2 Sol | Medium | 50.5% | $0.79 | 14,394 | $1.56 | 25.3 |
| GPT-6.2 Sol | High | 53.0% | $1.06 | 20,196 | $2.00 | 18.9 |
| GPT-6.2 Sol | Extra High | 53.8% | $1.23 | 24,471 | $2.29 | 16.3 |
| GPT-6.2 Sol | Max | 57.3% | $1.67 | 37,923 | $2.91 | 12.0 |
| GPT-6.1 Terra | Low | 34.9% | $0.17 | 4,826 | $0.49 | 117.6 |
| GPT-6.1 Terra | Medium | 43.6% | $0.37 | 11,023 | $0.85 | 54.1 |
| GPT-6.1 Terra | High | 46.7% | $0.55 | 16,969 | $1.18 | 36.4 |
| GPT-6.1 Terra | Extra High | 49.4% | $0.78 | 25,362 | $1.58 | 25.6 |
| GPT-6.1 Terra | Max | 54.6% | $1.56 | 61,488 | $2.86 | 12.8 |
| Gemini Helium | Low | 29.0% | $0.21 | 7,941 | $0.72 | 95.2 |
| Gemini Helium | Medium | 45.3% | $0.78 | 24,094 | $1.72 | 25.6 |
| Gemini Helium | High | 54.7% | $2.04 | 56,819 | $3.73 | 9.8 |
| Gemini Helium | Extra High | 57.4% | $2.01 | 78,188 | $3.50 | 10.0 |
| Gemini 4 Neon | Low | 45.5% | $1.26 | 19,580 | $2.77 | 15.9 |
| Gemini 4 Neon | Medium | 57.7% | $3.07 | 47,059 | $5.32 | 6.5 |
| Gemini 4 Neon | High | 63.7% | $6.54 | 88,596 | $10.27 | 3.1 |
| Gemini 4 Neon | Extra High | 65.4% | $10.67 | 136,273 | $16.31 | 1.9 |
| Gemini 4 Hydrogen | Low | 23.9% | $0.28 | 10,497 | $1.17 | 71.4 |
| Gemini 4 Hydrogen | Medium | 46.4% | $1.28 | 43,606 | $2.76 | 15.6 |
| Gemini 4 Hydrogen | High | 57.3% | $4.57 | 113,807 | $7.98 | 4.4 |
| Gemini 4 Hydrogen | Extra High | 61.4% | $8.09 | 205,981 | $13.18 | 2.5 |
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
| Muse Ember 1.1 | Low | 38.6% | $0.02 | 20,240 | $0.05 | 1000.0 |
| Muse Ember 1.1 | Medium | 42.5% | $0.03 | 28,416 | $0.07 | 666.7 |
| Muse Ember 1.1 | High | 45.8% | $0.04 | 36,704 | $0.09 | 500.0 |
| Muse Ember 1.1 | Extra High | 46.2% | $0.05 | 45,276 | $0.11 | 400.0 |
| Muse Ember 1.1 | Max | 47.1% | $0.06 | 54,930 | $0.13 | 333.3 |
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
| Gemini 4 Carbon (2026-12-01 price, derived) | Low | 55.0% | $17.28 | 48,526 | $31.42 | 1.2 |
| Gemini 4 Carbon (2026-12-01 price, derived) | Medium | 60.4% | $14.44 | 103,189 | $23.91 | 1.4 |
| Gemini 4 Carbon (2026-12-01 price, derived) | High | 61.5% | $17.04 | 114,518 | $27.71 | 1.2 |
| Gemini 4 Argon (2026-12-01 price, derived) | Low | 47.9% | $15.92 | 40,541 | $33.24 | 1.3 |
| Gemini 4 Argon (2026-12-01 price, derived) | Medium | 55.8% | $15.28 | 128,231 | $27.38 | 1.3 |
| Gemini 4 Argon (2026-12-01 price, derived) | High | 56.5% | $18.28 | 135,038 | $32.35 | 1.1 |

Source: [CursorBench 4.1](https://cursor.com/cursorbench), read 2026-12-20. Carbon and Argon costs are 2x the published figures because all of their rates doubled on 2026-12-01 while token use is unchanged (published introductory-price costs: Carbon $8.64 / $7.22 / $8.52; Argon $7.96 / $7.64 / $9.14). Composer 2.5 is not on 4.1; on 4.0 it scored 27.7% at $0.68/task. Unverified: Grok 4.7's cost per task looks high for its token counts, so treat its dollar figures as approximate.

## 7. Per-token list prices in Grok Build / Cursor (per million tokens)

| Model | Input | Cache read | Output | Billed from / Notes |
|---|---|---|---|---|
| Composer 2.5 | $0.50 | $0.20 | $2.50 | included pool (Fast: $3 / $15) |
| Grok 4.7 | $2 | $0.50 | $6 | included pool (Fast: $4 / $12; >256k input: $4 / $12, Fast $6 / $18) |
| Grok 4.6 | $2 | $0.50 | $6 | included pool (Fast: $4 / $12) |
| Grok 4.5 | $2 | $0.50 | $6 | included pool (Fast: $4 / $18) |
| GPT-6.3 Astra | $8 | $0.40 | $40 | external (Fast: 2x; >272k: 2x input/cache, 1.5x output; cache write 1.25x) |
| GPT-6.2 Astra | $8 | $0.40 | $40 | external (Fast: 2x; >272k: 2x / 1.5x; cache write 1.25x) |
| GPT-6.2 Sol | $2 | $0.10 | $10 | external (Fast: 2x; >272k: 2x / 1.5x; cache write 1.25x) |
| GPT-6.1 Terra | $1 | $0.05 | $5 | external (Fast: 2x; >272k: 2x / 1.5x; cache write 1.25x) |
| GPT-6 Luna | $0.10 | $0.01 | $0.50 | external (Fast: 2x; >272k: 2x / 1.5x; cache write 1.25x) |
| Claude Haiku 5.5 | $0.10 | $0.01 | $0.50 | external (5x above 100k input) |
| Claude Sonnet 5.5 | $2 | $0.10 | $10 | external (1M context, no surcharge) |
| Claude Opus 5.5 | $4 | $0.20 | $20 | external (1M context, no surcharge) |
| Claude Fable 5.2 | $8 | $0.20 | $40 | external (requires data-retention approval) |
| Gemini Helium | $1.50 | $0.075 | $7.50 | external (1M context, no surcharge; auto cache) |
| Gemini 4 Neon | $3 | $0.15 | $15 | external |
| Gemini 4 Hydrogen | $1.50 | $0.075 | $7.50 | external |
| Gemini 4 Carbon | $4 | $0.20 | $20 | external (doubled 2026-12-01) |
| Gemini 4 Argon | $4 | $0.20 | $20 | external (doubled 2026-12-01) |
| Gemini 3.8 Flash | $0.75 | $0.075 | $3.75 | external (doubles to $1.50 / $7.50 on 2027-01-01) |
| Muse Ember 1.1 (Meta) | $0.07 | $0.002 | $0.35 | external (free promo ended 2026-12-15; 1M flat; US residency: No) |
| Muse Wonder (Meta) | $4 | $0.20 | $20 | external (1M flat; US residency: No) |

Sources: [Grok Build Models & Pricing](https://docs.grok.com/build/agents-window/models-and-pricing) (read 2026-12-20). Note: the top table on that page still prints "Free" for Muse Ember 1.1, while the footnote on the same page specifies that free promotional pricing ended 2026-12-15 at 4:00 PM PST and standard rates ($0.07 / $0.002 / $0.35) apply thereafter. Gemini 3.8 Flash 2027-01-01 increase: [Omplify](https://omplify.com.au/articles/gemini-api-price-rise-december-january). OpenAI return agreement (2026-12-02): [Apidog](https://apidog.com/blog/openai-models-back-in-grok-build/).

## 8. Caveats

- Benchmarks run in different harnesses: Cursor's agent (CursorBench), Claude Code (Anthropic's charts), Codex CLI / Antigravity CLI / Muse Code / Grok Build CLI (Bug Hunt Bench). Results inside Grok Build may differ.
- Score differences of a point or two are within noise.
- CursorBench is run by Cursor / Grok Build, which co-trains Grok; it still ranks Grok below GPT-6.x, Gemini, and Claude.
- GPT-6.3 Astra (launched 2026-12-11) has no Design Arena or AA-LCR score yet. Gemini Helium (launched 2026-12-18/19) has no Bug Hunt Bench, Design Arena, or AA-LCR score yet. Re-evaluate both in the January 19 review.
- Composer 2.5 is built on Moonshot's Kimi K2.5. Cursor told a House inquiry (2026-11-20) it may phase out Chinese-origin open-weight models but set no date ([CNBC](https://www.cnbc.com/2026/11/20/cursor-chinese-ai-models-geopolitical-risk.html)). If Composer 2.5 is withdrawn, use Grok 4.6 Medium for quick edits until this guide is updated (CursorBench 4.1: 38.9% at $2.59, better and cheaper than Grok 4.7 Low at 31.5% and $2.73).
- Grok 4.8 and Composer 3 are not released as of 2026-12-20; Musk posted on 2026-12-17 that Grok 4.8 ships "next week" with Grok 4.9 in January ([TeslaNorth](https://teslanorth.com/2026/12/17/musk-grok-4-8-grok-4-9-release-timeline/)). Re-run this review when Grok 4.8 or Composer 3 ships.
- Cursor / Grok Build does not publish the size of the included pool.
