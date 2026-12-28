---
name: explaining-in-plain-language
description: Use when asked to explain a technical finding, bug, review comment, incident, or design decision to a non-technical audience — "in simple terms", "plain English", "human readable", "so a PM/client/manager can understand", "ELI5", or with a sentence/length limit.
---

# Explaining in Plain Language

## Overview

Translate a technical finding into prose a non-technical reader can retell accurately. Simplify the vocabulary, never the causality — the mechanism, the stakes, and the honest caveats all survive the translation.

## The Sentence Contract

The explanation IS this shape (scale slots to any sentence limit; with 3 sentences, one each):

1. **What happens** — the failure told as a story with everyday actors: the trigger, then the mechanism. ("When someone asks a question, the system starts a background job… if a stop request arrives at exactly the wrong instant, the job is killed before its own cleanup code ever runs.")
2. **Why it matters** — the consequence the reader would actually experience or observe, plus why existing safeguards don't save you, with the *because* intact. ("The system permanently believes an answer is still in progress, so that conversation is locked forever — and the new safety timer can't help because it works by killing the job, and this job is already dead.")
3. **How likely, and what now** — the honest odds, the recovery cost, and the size of the fix, in plain terms. ("Very unlikely in real use, but if it happens the only recovery is restarting the server — and the fix is small: make cleanup run no matter how the job ends.")

Numbered sentences are fine. A sentence limit is exact: "3 sentences" means 3.

## Translation Rule

Every technical term becomes a description of its *role*, not a simpler synonym:

| Source | Plain version |
|---|---|
| `task.cancel()`, `finally` block | "killing the job", "its own cleanup code" |
| 409 / HTTP codes | "an 'already running' error" |
| thread / coroutine / worker | "background job", "that conversation" |
| reaper, watchdog, `MAX_LIFETIME` | "the cleanup service", "the safety timer" |
| redeploy-only recovery | "the only fix is restarting the whole server" |

Code identifiers, line numbers, acronyms, and programming-language concepts (race condition, deadlock, mutex, coroutine) don't appear at all — say what the thing *does for the reader* instead.

## Leak Scan (final step, always)

Reread the finished draft side-by-side with the source: every noun the draft shares with the source text (thread, reader, queue, worker, sentinel, timeslice, language or protocol names) is a leak — replace it with its role for this audience. A word passes only if a non-technical reader uses it in the same sense in daily life ("job" passes; "thread" does not). Do the scan on the draft you actually wrote, not from memory.

## Fidelity Checks

- **Causality survives.** If the source says the safeguard fails *because* X, the plain version carries that because. A reader who retells it must retell the real mechanism.
- **Honesty markers survive.** Likelihood ("narrow window"), severity ("permanent capacity loss"), and fix size ("the fix is small") change decisions — keep all three even under a tight sentence budget.
- **Litmus:** could a project manager repeat this at standup and be *correct*, not just fluent?

## Common Mistakes

| Mistake | Fix |
|---|---|
| Swapping jargon for softer jargon ("thread" → "process") | Describe the role: "background job writing the answer" |
| Dropping the likelihood caveat | Reader over- or under-reacts; keep the odds |
| "There's no automatic recovery" with no why | Carry the because: the safeguard fails *because* the job is already dead |
| Vague consequence ("affects other parts") | Name what the reader would see: "that chat is locked with an 'already running' error" |
