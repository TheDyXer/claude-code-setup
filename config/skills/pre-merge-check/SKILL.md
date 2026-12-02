---
name: pre-merge-check
description: Final "can a human own this?" check on a code change before it is called done, committed, pushed or opened as a PR. Checks that every new piece can be explained, that risky areas (login/auth, payments, secrets, user input, SQL or HTML output, service boundaries) are treated as untrusted, that nothing duplicates code the project already has, and that complex logic has tests and outside calls have timeouts and fallbacks. Fixes the small things, then gives a SHIP / FIX FIRST verdict. Use it on your own before saying a coding task is finished and before any git commit, push or PR, and whenever the user asks "can I ship this?", "is this ready?", "check before merge", "review my changes before I push" or "commit it", even if they never say "check". Skip it for edits with no logic in them (docs, comments, formatting, plain config values).
---

# Pre-merge check

AI-written code tends to pass tests, look clean and ship fast, while nobody can say why it is built that way. The gap between how much code exists and how much of it a human understands grows quietly until production breaks and nobody can debug it. This check closes that gap for one change before it leaves your hands: if you cannot explain a piece, the person merging it cannot either.

## 1. Find the change

- In a git repo: `git status`, then `git diff HEAD` (plus `git diff --cached` if things are staged). On a branch, also diff against the base branch.
- No git: the files you created or edited in this session.
- Read enough of the surrounding code to know what each changed part talks to: its callers, the data it receives, where its output goes.

## 2. Explain every part

For each new or changed function, branch, file, dependency and config switch, write one line saying why it exists in terms of the user's request. You can't write the line, or the honest line is "might be useful later"? Then that part is a problem: delete it, or fix it until you can explain it. Also check that the change does what was asked and nothing more.

## 3. Treat risky areas as untrusted input

Models copy patterns from public code, and much of that code is insecure, so put each change that touches one of these areas through a real check:

| Area | Check |
|---|---|
| User input (query, body, headers, files, form fields) | Validated or typed where it enters the system |
| SQL / shell / file paths | Parameterized queries, no string-built commands, no path traversal |
| HTML / templates | Output escaped; no raw user text in innerHTML or `|safe` |
| Logs | No secrets or raw user input in log lines |
| Secrets | No keys, tokens or passwords in the code, tests or fixtures; read from env/config |
| Auth / payments / permissions | Access check present on every new route or action; amounts are not taken from the client |
| Service boundaries | The contract with the other side holds: field names, units, null handling |

For a large change to auth or crypto, say so and suggest a full `security-review` as well.

## 4. No duplication, no bloat

- Before you accept a new helper, search the codebase for one that already does the job (grep for likely names and for the core expression). If one exists, use it.
- Look for copy-pasted blocks inside the change and against existing code.
- Flag wrappers, options, layers and "for later" code nobody asked for.

## 5. Complexity, tests, fallbacks

- A function with deep nesting or many branches (more than about 10 decision points) needs a human's careful reading: point it out by name.
- New logic that is not trivial (a branch, a loop, a parser, money or security) needs at least one test. Run the project's tests and report the real result. Never write "tests pass" without running them.
- Every network, AI, database or other outside call in the change needs a timeout, error handling and a sensible fallback or error message. Keep slow AI calls out of the request path when the project already has queues or background jobs.

## 6. Fix what's small, report what's not

Fix these yourself, then rerun the tests: a missing escape or parameterized query, a hardcoded secret moved to env, a duplicate helper swapped for the existing one, dead or unexplained code removed, a missing timeout, a missing small test.

Report these and don't fix them: design choices, anything that changes behavior the user may depend on, anything that needs a decision from the user.

## 7. Answer in this shape

Keep it short. The user should be able to decide in one read.

```
PRE-MERGE: SHIP            (or: PRE-MERGE: FIX FIRST)

Fixed:
- path/file.ext:42 — what was wrong → what you changed

Still open:
- path/file.ext:88 — the problem in plain words → what to do about it

Why each part exists:
- searchUsers(): the search box the user asked for
- rateLimit middleware: protects the new public endpoint

Tests: <command> → <real result>
Not checked: <anything you could not verify>
```

**FIX FIRST** if any of these remain: an open problem in a risky area from step 3, a part nobody can explain, failing tests, or new non-trivial logic with no test. Otherwise **SHIP**. Leave out empty sections. If the change is clean, say so plainly: SHIP with the "why" lines. Don't invent problems to look thorough.
