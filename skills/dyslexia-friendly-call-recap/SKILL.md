---
name: dyslexia-friendly-call-recap
description: Post-call recap pattern that returns an agent phone call's result in a dyslexia-friendly format — one-line outcome, key facts in a table, every fact tagged VERIFIED / SAID, NOT READ BACK / UNKNOWN — gated by 7 verification checks with a PASS / FIX / BLOCKED verdict. Use after any completed agent phone call whose result a person will read and act on. Places no calls.
---

# Dyslexia-Friendly Call Recap

**A pattern, not a dialer.** This skill runs *after* a phone call that another agent or host already placed. It turns the call result into a recap a dyslexic reader can trust and re-read, and it checks that result before anyone acts on it.

It is provider-agnostic: it works on the result of a CALL-E call, another voice provider's call, or a human-placed call with a transcript. It places no calls, creates no schedules, and executes nothing.

**Status, stated plainly:** a checklist and formatting pattern, contributed as a template. It is not tested production software, and a recap verdict is not proof that the underlying call was recorded correctly — it is a structured check of what the record shows.

## Why this format

For some readers with dyslexia, a written recap can make spoken dates, times, and numbers easier to re-check. Preferences vary; use this format when the reader wants it. The recap must be:

- **Written, not audio** — something the reader can re-check at their own pace
- **Tables first** — big labels, short phrases, no long paragraphs
- **Honest about certainty** — every fact carries a tag, and a fact the call never established is UNKNOWN, never guessed

## When to use it

- After any agent-placed call that produced facts someone will act on: a booking, a price, an appointment, a confirmation number, a promised callback
- When the reader prefers or needs a short, structured, re-readable summary over a transcript or a recording
- Before any follow-up action is taken from a call result (calendar write, payment, follow-up message)

Do not use it to place, schedule, or retry a call. It has no calling capability.

## The workflow

Before using this workflow, read `references/safety.md` for privacy, consent, action limits, and high-consequence boundaries.

### Step 1 — Collect the source record

Gather, from the host: the call goal, the transcript or result record, who was spoken with (name and role), and any earlier calls to the same destination. If there is no transcript or result record, return **BLOCKED — outcome UNKNOWN; no source record.**

### Step 2 — Build the recap in this exact shape

| Piece | Format |
|---|---|
| Outcome | 1 short line only |
| Key facts | A table: fact, value, tag |
| Tags | **VERIFIED** = said on the call, read back, and confirmed by the other side. **SAID, NOT READ BACK** = stated, never read back. **UNKNOWN** = never established on the call |
| Promises made to the reader | A table: promise, who made it, due date |
| Next steps | A table: step, owner, due date |
| Consent notes | Whether the source call had explicit user intent, disclosed it was an AI/agent call, and confirmed the right party — stated plainly if any is missing |

### Step 3 — Run the 7 gates

| Gate | Check |
|---|---|
| 1. Transcript reliable? | No loops, repeated phrases, or words nobody said. If the transcript itself is suspect, say so and stop. |
| 2. Summary faithful? | Every claim in the recap points to a real line in the transcript. No line = claim removed. |
| 3. Real date + time? | A weekday must match its calendar date. Times carry AM/PM and a time zone. "Next Tuesday" is not a date. |
| 4. Math recomputed? | Every price, total, discount, and balance is re-added. Spoken math is never trusted. |
| 5. IDs exact? | Confirmation, case, and booking numbers are compared character by character. One wrong digit fails the gate. |
| 6. Corrections carried through? | If a value was corrected mid-call, the corrected value — not the first-heard value — is the one in the recap. |
| 7. Matches earlier calls? | Amounts, dates, and times are compared with any earlier call to the same destination. A clash is flagged, never silently merged. |

### Step 4 — Give one verdict

| Verdict | Meaning |
|---|---|
| ✅ PASS | All 7 gates pass. The facts may be used. |
| 🔧 FIX | A gate failed but one value can be re-confirmed on a second channel. The re-confirmed value waits for the user's approval. |
| ⛔ BLOCKED | A gate failed and cannot be repaired from this call. Nothing is acted on. When in doubt, do not act. |

**No-action rule:** no calendar change, no payment, and no follow-up message is made from a recap until its verdict is PASS. This skill itself never performs those actions; the host or a human does, after the verdict.

## Credits and relation to existing skills

The gates adapt patterns from skills already in this repository, credited here in full: `verity-verification-core` (verdict gating), `call-post-summary-faithfulness-auditor`, `call-temporal-anchor-auditor`, `call-arithmetic-accuracy-auditor`, `call-cross-call-consistency-checker`, `call-correction-propagation-auditor`, `call-transcript-reliability-gate`, `exact-ref`, `provenance-grade`, and `call-summarizer`.

What this skill adds is the reader-side format and the bundle: those checks, run as one end-to-end recap, written for a dyslexic reader. The repository's existing accessibility work (`relayme`, `RelayGoal`, `accesscall`, `is-it-accessible`) serves deaf, hard-of-hearing, non-speaking, and physical-access needs; this skill covers the reading side.

## Files

- `references/safety.md` — safety rules: no dialing, no action before PASS, commit limits, data minimization, high-consequence boundaries, consent notes, cancellation behavior
- `references/examples.md` — two fully fictional worked examples: a hotel confirmation that passes all 7 gates, and a clinic appointment that is BLOCKED by a weekday/date mismatch and a one-digit confirmation-number error
