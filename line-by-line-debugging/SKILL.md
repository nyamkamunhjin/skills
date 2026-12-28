---
name: line-by-line-debugging
description: Use when the user asks to explain a bug or code path line by line, trace how a request or response actually flows, or confirm a hypothesis like "I think it's calling the balance endpoint". Produces a call-chain walkthrough with exact file:line references, the relevant code, real runtime values, the first point where the data diverges, and the root cause and fix.
---

# Line-by-Line Debugging

## What this skill produces

A walkthrough that lets the reader see the bug happen, not just hear the conclusion. The reader should be able to point at the exact line where the wrong value is introduced.

## When to use

- "Explain this like you're debugging, line by line."
- "Walk me through how this request works."
- "What is calling what?"
- "I think it's the balance endpoint, right?"
- "Why does the UI show X but the action uses Y?"
- Any bug report where a value crosses several layers.

## Method

### 1. Pin the symptom and the entry point

Write one sentence: what the user observed, and the exact route or function that should produce it.

If the user offers a hypothesis, verify it before agreeing:

- find the route or handler;
- find who calls it;
- say whether it is the entry point, a middle hop, or a red herring.

Do not start with the fix.

### 2. Draw the call chain

Use a compact diagram:

```text
caller -> route -> handler -> service -> repository -> external system
```

Name the actual functions and files. Keep it short.

### 3. Walk each hop in order

For every hop, show:

- `file:line`;
- only the lines that matter, not the whole file;
- the actual value entering and leaving (IDs, balances, flags, API keys, response fields);
- what the next hop assumes about that value.

Use a table when several values are in play:

| Hop | Code | Actual value | Assumption |
|---|---|---|---|
| ... | ... | ... | ... |

### 4. Mark the first divergence

Find the first place where the actual value stops matching what the next step assumes. This is the bug's location, even if the symptom appears later.

Examples:

- a parameter is accepted but discarded (`_ = subAccountId`);
- two paths resolve the same user through different identifiers;
- a read uses key A while a write uses ID B;
- a fallback returns a different object than the caller expects.

State it explicitly: **"This is the divergence."**

### 5. Explain the downstream symptom

Trace from the divergence to the user-visible result. Show why the wrong value produces exactly the observed error or message, not a different one.

### 6. Root cause and fix

- One sentence for the root cause.
- The smallest correct fix.
- What the fix does **not** repair: existing bad data, already-deployed old images, cached state.
- Any verification step: query, log, curl, or test.

## Output template

```markdown
**Symptom:** ...
**Entry point:** `file:line` (`function`)

**Call chain**
```text
...
```

**Walkthrough**
1. `file:line` — ...
   ```code```
   Value: ...
2. ...

**First divergence:** `file:line` — ...

**Why the symptom appears:** ...

**Root cause:** ...

**Fix:** ...

**Still needed:** ...
```

## Worked example

**Symptom:** the UI shows 100 USDT, but a sell of 100 fails with "insufficient balance".

**Entry point:** `GET /account/balances` -> `GetBalances`.

**Call chain**

```text
UI -> GetBalances -> balance service -> external client -> provider
```

**Walkthrough**

1. `GetBalances` reads the internal ledger and asks the balance service for the live row.
2. The balance service calls `GetUserAssets(ctx, ..., sub.ExternalAccountID)` with the real account ID.
3. `GetUserAssets` accepts `subAccountId`, then discards it:

   ```go
   _ = subAccountId
   ```

   The request goes out with only the API key.

4. The provider resolves the API key to a different account, so the read returns 100 while the real account holds 94.7.
5. The sell pre-check uses the same read and passes; the transfer uses the real account ID and fails.

**First divergence:** `GetUserAssets` drops `subAccountId`. The read path resolves by key; the write path resolves by stored ID.

**Root cause:** two parts of the system identify the same user through different accounts.

**Fix:** make the credential point at the real account, or make the read use the same account ID as the transfer.

**Still needed:** repair the already-stored credential; the code fix only stops future overwrites.

## Evidence rules

- Quote the real line. Do not paraphrase code you have not read.
- Use real values from logs, DB rows, HTTP responses, or a direct query. Label anything inferred as inferred.
- If two components disagree, show both values side by side.
- Prefer one precise trace over three vague hypotheses.
- If you cannot inspect a layer, say so and mark the boundary.

## Style

- Direct and calm. No filler, no apology loop.
- Define a term the first time it matters.
- Separate "what the code intends" from "what actually happens."
- Keep the reader oriented: say which hop you are on.
- End with the actionable next step, not a summary of the summary.

## Anti-patterns

| Don't | Do |
|---|---|
| "It's a caching issue" with no trace | Show the cache key and the stale value |
| Dump a 200-line file | Quote the 3-8 lines that decide the behavior |
| Explain the fix before the failure | Walk the failure first |
| Treat the user's hypothesis as fact | Verify the entry point, then confirm or correct |
| Blame the last layer | Find the first divergence |
