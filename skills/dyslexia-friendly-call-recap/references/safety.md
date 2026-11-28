# Safety — dyslexia-friendly-call-recap

## What this skill is

This skill is **post-call only**. It reads the result of a call that another agent or host already made, then formats and verifies that result.

It never places a call.

## 1. This skill never dials

- This skill has no dialer, no phone API call, and no scheduler.
- It cannot start a call, retry a call, or call someone back.
- It creates **no recurring schedule** — hidden or otherwise.
- It creates **no duplicate jobs**. Running it twice on the same call result only formats the same result twice. It never triggers a second call.
- If a follow-up call is needed, a human or the host decides that, outside this skill.

## 2. No action until the verdict is PASS

- This skill only produces a recap and a verdict: **PASS**, **FIX**, or **BLOCKED**.
- Nothing in the recap may be acted on until the verdict is **PASS**.
- On **FIX**: the one failed value must be re-confirmed on a second channel, and the user must approve it before any action.
- On **BLOCKED**: do not act. When in doubt, do not act.
- This skill itself executes nothing. Any action after a PASS is taken by the host or a human, not by this skill.

## 3. Commit limit

This skill never commits anything. It must never:

- Book or change an appointment
- Pay, charge, or agree to a price
- Cancel anything
- Accept an offer, a contract, or terms

A recap that reports a booking, payment, or cancellation is reporting what the **source call** said — it is not proof the action happened, and this skill does not perform it.

## 4. Data minimization

- Show only the facts the recap needs. Nothing extra.
- **Mask phone numbers** in every recap and summary. Show at most the last 4 digits (example: `••• 4605`). Source numbers should be in E.164 format in the host's records, never printed in full here.
- **Never print a full card number, account number, or government ID number** — not even if it appears in the transcript. Show at most the last 4 characters, or omit it.
- **No credential exposure.** Never include passwords, API keys, tokens, PINs, or one-time codes in a recap, even if one was spoken on the call. Replace it with `[redacted]`.
- Do not echo back personal data the call did not need for its stated goal.

## 5. No guessing

- Every fact in the recap is tagged: **VERIFIED**, **SAID, NOT READ BACK**, or **UNKNOWN**.
- If the call did not establish a fact, the recap says **UNKNOWN**. It is never filled in by guessing, by a prior call, or by what "usually" happens.
- Voicemail, no-answer, and refusal are **not** confirmation of anything.
- If a value was corrected during the call, the recap uses the corrected value and notes the correction.

## 6. High-consequence boundaries

This skill is a formatting and checking pattern. It gives no advice and makes no decisions in these areas:

| Area | Rule |
|---|---|
| **Medical** | Recap only what was said. No diagnosis, no treatment view, no triage. Route any medical question or urgent symptom to a human clinician. |
| **Legal** | Recap only what was said. No legal advice and no view on rights, liability, or deadlines. Route to a qualified human. |
| **Financial** | Recap amounts only after the math is re-checked. No financial advice, no payment execution. Route disputes and commitments to a human. |
| **Emergency** | This skill is **not** an emergency system. If a transcript shows a medical emergency, self-harm cue, or immediate safety threat, flag it at the top of the recap for immediate human review. Do not summarize it as a routine item. |

## 7. Consent and right-party notes

- The recap must carry forward, from the source call, whether:
  - The user gave **explicit intent** for the call to be made.
  - The call **disclosed** it was an AI / agent call.
  - The **right party** was confirmed before private information was shared.
- If any of these is missing or unclear in the source record, the recap must say so plainly at the top — it must not present the result as clean.
- This skill does not grant consent, verify identity, or give permission to disclose anything. It only reports what the source call recorded.
- Contact preferences stated on the source call (for example, "do not call again") must appear in the recap and be honored by the host. A "do not call" is a cancellation of future contact: this skill flags it, and the host must not schedule further calls to that number.

## 8. Cancellation behavior

- This skill creates nothing, so there is nothing to cancel inside it.
- If the source call involved a recurring schedule owned by the host, the recap must state the schedule's cancellation path as recorded by the host — or mark it **UNKNOWN** if the host did not record one.
- A cancellation request made during the source call must be reported in the recap as its own item, never buried in the summary.
