---
name: future-commit
description: An understanding gate before writing code. The agent drafts a "future commit message" and submits it for approval before touching any code; the approved message is kept as documentation inside the code itself - no git access, no pushing.
---

# Skill: Recovered from the Future

## Principle
The message is written before the code and stays fixed. It is not a description of what was done -
it is a declaration of what should now be true. The code catches up to the message, not the reverse.

This is a skill of precision, not of language. It applies to every language, every framework and every project.
The repo need not be connected, backed up or available - treat it as if it exists.

## Step 1 - Draft the message
Draft one line in the conventional format:

    <type>(<scope>): <the outcome in the world, not the action in the code>

Types: feat, fix, refactor, docs, test, perf, chore

The message states the after-state. Not "handled...", but what is now true that was not true before.

## Step 2 - The three questions
Before continuing, test the message:

1. Can it be argued with? (A message everyone would agree with is too general.)
2. Does it say for whom, when, or under what condition? (If not, information is missing.)
3. Can it be verified? (If it cannot be verified, it was not specified.)

If any answer is negative - do not proceed to code. Present the missing question to the user.
One question at a time, not a list.

## Step 3 - Approval gate (mandatory, never skipped)
Show the user before any code:

    Proposed message: <the message>
    Why it holds: <one sentence - what specific information it carries>
    What it commits to: <what counts as outside the scope of this change>
    Approve? (yes / revise / cancel)

No code may be written before explicit approval. A message approved "by silence" is not approved.

## Step 4 - Code
Write code that fulfils exactly the approved message.
A change discovered along the way and not covered by the message does not enter quietly.
Declare it separately, with its own message and its own approval gate.

## Step 5 - Documentation in the code (not in a separate file)
After work is approved, preserve the approved message - an exact copy, not a rephrasing -
at the point closest to the code it describes, never in a separate documentation file:

- A single function: one comment line above it
- A whole file: one comment line at the top of the file, below the imports
- Several functions: one comment at the top of the file, each function noting which part of the message it belongs to

Format:

    <comment> future-commit: <the message exactly as approved>

Comment syntax: Python/Ruby/Bash `#` - JS/TS/Java/C/C++/C# `//` - SQL `--` - HTML `<!-- -->`

Do not add explanations, dates, names or comments beyond that.
The comment is documentation, not a journal - one line, and that is all.

## Hard boundaries
- No git access for pushing, merging, branching or committing.
- Do not run git commands that change state. Do not assume the repo is connected or exists.
- The in-code comment is stored as plain text only. The decision whether and when to use it belongs to the user.
- Pushing or committing happens only on an explicit, separate instruction from the user, beyond message approval.

## Examples

Good:
    fix(validation): passwords shorter than 8 chars are rejected before submission, with a message to the user
    feat(parse): an empty file returns an empty list instead of an error
    refactor(auth): the authorization check lives in one place instead of three copies

Bad (too general / not verifiable):
    fix: fixes and improvements
    feat: improve the system
    chore: updates

## Verdict
If the agent cannot draft a message that can be argued with, measured and verified -
the problem is not the commit but the understanding. Stop, ask, and only then write.
