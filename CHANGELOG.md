# Changelog

## 2026-12-20

- **Included defaults unchanged.** Grok 4.8 (teased Dec 17 for "next week") and Composer 3 have not shipped yet, so all six included defaults remain Grok 4.7 (High / Extra High) and Composer 2.5.
- **External escalation picks updated in four categories** following OpenAI's return to Grok Build (2026-12-02) and the launch of GPT-6.3 Astra (2026-12-11):
  - **Planning / architecture:** escalate to **GPT-6.3 Astra Medium** (56.5% at $1.86/task, 10.8 tasks/$20; upgrade to GPT-6.3 Astra High at $4.27 for hardest bets; non-OpenAI fallback Gemini 4 Neon Medium at $3.07). Replaces Gemini 4 Neon Medium as primary pick (similar score, 39% cheaper).
  - **GUI / front-end design:** escalate to **GPT-6.3 Astra Medium** (#1 WebDev Arena at 1942 Elo, +123 over Opus 5.5 and +302 over Grok 4.7; $1.86/task on CursorBench). Keep **Opus 5.5 Medium** as visual-taste fallback until GPT-6.3 Astra has a Design Arena score.
  - **Bulk implementation:** escalate to **GPT-6.2 Sol High** for scoped retries (53.0% at $1.06/task, 18.9 tasks/$20; replaces Sonnet 5.5 High) and **GPT-6.3 Astra Medium** for hard multi-file work (56.5% at $1.86/task; replaces Opus 5.5 Medium as primary pick).
  - **Debugging / code review:** escalate to **GPT-6.2 Sol High** (49.7 bugs for $4.14, 240 fixes/$20; upgrade to **GPT-6.3 Astra High** at 59.7 bugs for $19.32; non-OpenAI fallback Gemini 4 Neon Medium, which dropped to 44.0 bugs for $11.26 on its Dec 1 re-run).
  - **Quick edits** (Composer 2.5, no escalation) and **Long-context refactors** (escalate to **Opus 5.5 Medium** for flat 1M pricing and 91.2% ProgramBench, since GPT-6.x adds a 2x input / 1.5x output surcharge above 272k) stay the same.
- **New models evaluated:**
  - **GPT-6.3 Astra** (Dec 11, $8/$40): #1 on CursorBench 4.1 (67.7% Max; 56.5% Medium at $1.86), #1 on Bug Hunt Bench (64.7 Max; 59.7 High at $19.32), #1 on WebDev Arena (1942 Elo).
  - **GPT-6.2 Sol** (restored Dec 2, $2/$10): best value-per-task coding escalation (53.0% High at $1.06/task on CursorBench; 49.7 bugs for $4.14 on Bug Hunt Bench).
  - **Gemini Helium** (Dec 18–19, $1.50/$7.50, 1M flat-rate): strong non-OpenAI contender (54.7% High at $2.04, 57.4% Extra High at $2.01 on CursorBench; 1755 WebDev Elo). Watch for Bug Hunt Bench and AA-LCR scores in January.
  - **Muse Ember 1.1** (Dec 7–8, $0.07/$0.35 after Dec 15 free promo, US data residency: No): ultra-cheap overflow option (45.8% High at $0.04/task, 500 tasks/$20; 34.2 bugs for $0.42), though below Grok 4.7 Extra High on quality.
- **Hard rules updated:** Rule 9 now notes GPT-6.x's 272k surcharge threshold; Rule 12 replaced the obsolete OpenAI cutoff warning with a US data residency note for Meta's Muse models.
- **Next review:** 2027-01-19 (monthly cadence moved to the 19th).

## 2026-12-01

- **No default or escalation changed.** Every category keeps the same models and effort levels as 2026-11-20:
  - Planning: Grok 4.7 Extra High; escalate to Gemini 4 Neon Medium (fallback Opus 5.5 Medium).
  - UI: Grok 4.7 High; escalate to Opus 5.5 Medium.
  - Implementation: Composer 2.5 for scoped work, Grok 4.7 High for ambiguous work; escalate to Sonnet 5.5 High (scoped) or Opus 5.5 Medium (hard multi-file).
  - Debugging: Grok 4.7 Extra High; escalate to Gemini 4 Neon Medium (Anthropic alternative Sonnet 5.5 High).
  - Quick edits: Composer 2.5.
  - Long-context refactors: Grok 4.7 High in chunks under 256k; escalate to Opus 5.5 Medium.
- Pricing and availability:
  - Gemini 4 Carbon and Gemini 4 Argon doubled to $4 / $0.20 / $20 per million tokens on 2026-12-01. Their CursorBench and Bug Hunt costs are now shown at 2x, and a new hard rule says not to use them without an OK.
  - Gemini 3.8 Flash doubles on 2027-01-01.
  - OpenAI's GPT-5.6 models no longer appear in Cursor's price list (access was announced through 2026-11-25). A new hard rule says not to depend on them.
  - Cursor was renamed Grok Build on 2026-11-30; models and billing are unchanged.
  - No Grok 4.8 or Composer 3 release yet.
- Evidence refreshed:
  - Bug Hunt Bench (updated 2026-11-25): Gemini 4 Neon re-run, Medium now 48.3 bugs for $11.10, so the debugging gap over Grok 4.7 Extra High is +19.3 bugs.
  - UI arenas re-read: Opus 5.5 leads Grok 4.7 by 181 Elo (WebDev) and 86 Elo (Design Arena).
  - Added Grok 4.6 (included), Gemini 4 Hydrogen, and Gemini 4 Argon rows from CursorBench 4.1, Bug Hunt Bench, the UI arenas, and AA-LCR.
  - Grok 4.6 scores 81.0% on AA-LCR, above Grok 4.7's 76.7%. Not enough to change the long-context default, because Grok 4.7 is stronger at coding on CursorBench.
  - Subagent model behavior is now cited from the docs: custom subagents inherit the parent's model; built-in ones choose their own.
- Next review: 2027-01-01.

## 2026-11-20

- First published version of `MODEL_GUIDE.md`.
- Per-category defaults with explicit effort levels:
  - Planning: Grok 4.7 Extra High.
  - UI: Grok 4.7 High.
  - Implementation: Composer 2.5 for scoped work, Grok 4.7 High for ambiguous work.
  - Debugging: Grok 4.7 Extra High.
  - Quick edits: Composer 2.5.
  - Long-context refactors: Grok 4.7 High, in chunks.
- Escalation picks, each needing the owner's OK per task:
  - Gemini 4 Neon Medium for planning and debugging.
  - Opus 5.5 Medium for UI design, hard multi-file work, and refactors over 256k.
  - Sonnet 5.5 High for scoped implementation retries.
- Costs are measured per task (tokens actually used times list price), not per-token list price. The source is CursorBench 4.1 (2026-11-18), plus Terminal-Bench 4.0, the SWE-bench Pro subset, Bug Hunt Bench, LMArena WebDev, Design Arena, and AA-LCR.
- Hard rules added:
  - Run at standard speed.
  - Never run Sonnet above High.
  - No Extra High, Max, or Fable on external models without an OK.
  - Set the model and effort explicitly on every launch, and verify them.
- Next review: 2026-12-18.
