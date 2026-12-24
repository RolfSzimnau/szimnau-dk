---
name: sharpen
description: Improve a rough prompt before doing the task. Use when the user types /sharpen, or at the start of any substantial or ambiguous task request (build, fix, research, write, configure). Skip for short replies, confirmations and clear one-step requests.
---

Take the user's prompt, improve it, then execute the improved version. Do not execute the original.

## 1. Classify

- **Clear and small** (one obvious action, no real ambiguity): say "Prompt is clear, doing it" and execute. Stop here.
- **Substantial or vague**: continue.

## 2. Gather facts

- Read the repo first (code, CLAUDE.md, git log) for anything it can answer. Never ask the user what the code already shows.
- Research only when the task depends on facts that change: library APIs (Context7), Microsoft or Azure behavior (Microsoft Learn), vendor docs. Skip research for stable, general knowledge.
- Note anything you could not verify.

## 3. Rewrite

Produce a prompt of 5 to 10 lines covering only what applies:

- Goal: what should be true when done.
- Scope: what is in, and what is explicitly out.
- Constraints: repo rules, style, language, compatibility.
- Output: files, format, where it goes.
- Done when: how to check it worked (build, validate, test).

Hard rules:

- Never add scope. Clarify what the user asked for, nothing more. If the original prompt could mean two different things, say so under Assumptions.
- Keep the user's own terms and wording where they are clear.
- Respond in English. Follow the user's saved style preferences.

## 4. Show it

Print in this order:

1. **Improved prompt** (the 5 to 10 lines).
2. **Assumptions** (short list, each one a thing the user can veto).
3. **Researched** (one line per source, or "nothing needed").

## 5. Ask or go

- Ask one question only if its answer would change the result. Wait for the answer.
- Otherwise say "Proceeding unless you stop me" and execute the improved prompt in the same turn.
- Anything hard to reverse (push, delete, deploy, send): confirm first, even if the user approved the rewrite.

## What this skill is not

It runs on `/sharpen` and on substantial or ambiguous task requests. Short replies like "yes" or "go ahead", and clear one-step requests, are never sharpened.
