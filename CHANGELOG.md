# Changelog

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
