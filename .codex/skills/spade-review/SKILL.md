---
name: spade-review
description: Get an independent second opinion on a SPADE Scope, Plan, or delivered diff. Use when someone says "second opinion", "review this", "challenge this", or "review the delivery", and when invoked by /spade, /spade-plan, or /spade-evaluate.
---

# SPADE review

Read `.spade/config` if present.
Follow `references/FRAMEWORK.md` § Review as the single definition of review policy.

## Modes

### Scope and Plan review

Review a Scope, a Plan, or both together.
When `/spade` invokes this skill before code, at the Plan level or for a full Plan at the Deliver level, review the Scope and Plan together.
A lean Plan gets no review before code.
Check whether the intent, acceptance criteria, approach, risks, and tasks agree and give delivery a sound finish line.

### Delivery Review

Resolve and record exact base and head commit SHAs before dispatch.
Give every reviewer the same fixed `base..head` range.
Ask the three questions from `references/FRAMEWORK.md` § Review:

1. Does the diff meet every acceptance criterion?
2. Does the diff meet the repository's own standards, including its architecture, patterns, anti-patterns, conventions, and checks?
3. Does the diff do anything the Scope did not ask for? Work that contradicts something the Scope states (its intent, a constraint, or an out-of-scope item) is a blocking finding; behaviour no criterion asked for goes in the report's `Unrequested` list, and being unasked-for is never on its own a blocking problem. A real defect inside that work still blocks under question 1 or 2.

An uncommitted working tree can receive only a provisional review and cannot support PASS.
A commit after the review makes the report stale.

Delivery Review runs at most three rounds on one PR.
Round 1 covers base..head.
Rounds 2 and 3 cover the new commits (previous head..new head) plus every finding still open, and the prompt lists settled findings (fixed, contested, pre-existing) so they are not raised again.
The round whose result supports PASS must cover the full base..head on the final head; when the last round was diff-only, run that full pass as round 3.
If a blocking finding is still open after round 3, stop: that is tripwire 2, and the approach needs rethinking rather than a fourth round.

## Choose reviewers

Use one general reviewer by default.
Add a lens reviewer only when the change carries the matching risk in the table in `references/FRAMEWORK.md` § Review.
Do not copy the table here or add reviewers for generic coverage.
Run added lens reviewers in parallel when the host supports it.

Dispatch each review through `spawn_agent with a self-contained prompt and no inherited conversation` to the `spade-reviewer` agent.
When the host ships the reviewer as `references/personas/spade-reviewer.md` instead of a registered agent, put that file's instructions at the top of the prompt.
When ANTI-PATTERNS.md has many rules, split them across reviewers so each rule gets a clean look.
Reviewers work independently and do not receive another reviewer's findings.

## Build the prompt

The reviewer cannot see the conversation, so every prompt must stand alone.
Include:

- the review mode and lens;
- the complete Scope and Plan material needed for the review;
- relevant project context and repository paths;
- the exact base and head SHAs for Delivery Review;
- for Delivery Review, the diff itself: the output of `git diff <base>..<head>`, or for a large range the changed-file list and each file's diff, because a reviewer with read-only file tools cannot resolve a SHA range;
- the three Delivery Review questions when that mode applies;
- relevant constraints from `ARCHITECTURE.md`, `PATTERNS.md`, and `ANTI-PATTERNS.md`, or instructions to read those files;
- the required output contract below.

Do not summarise away acceptance criteria, constraints, or changed behaviour that the reviewer needs to verify.

## Output contract

Each reviewer returns only problems it would block the merge or Plan for.
Every blocking finding must include:

- a file and line, diff location, or Scope or Plan section;
- why it is wrong;
- how to show it fails.

In Delivery Review, behaviour no acceptance criterion asked for goes in a separate `Unrequested` list, each with its location and what it does; refactors, tests, and docs that serve a criterion stay out of it.
Suspicions that the reviewer could not prove belong in a separate `Unconfirmed` list.
Every unconfirmed item says where the reviewer looked.
Style preferences and nits stay out.
When there are no blocking problems, the reviewer says `No blocking problems.` plainly.

## Verify and report

If a reviewer fails to run, returns nothing usable, or reports `Not run`, retry it once, with the diff in the prompt if that was what it lacked.
If it still fails, list that lens as `not run` in the report; a `not run` lens never counts as a clean review and blocks an agent-recorded PASS.

Check each finding against the cited material and reproduce its evidence where practical before accepting it.
Move anything that cannot be confirmed to the unconfirmed list, with where you looked.
Drop duplicates and keep the clearest location and failure evidence.
Confirm each pre-existing item with `git show <base>:<path>` before accepting the tag; raise each confirmed one as a Lead (`/leads`), and it does not block.

Every accepted blocking finding ends with one disposition, recorded in the report:

- **fixed**: name the commit;
- **contested**: cite evidence the reviewer could have read (a file and line, a command and its output) showing the finding is wrong; wanting to contest is not evidence;
- **escalated**: only the human can judge it;
- **pre-existing**: confirmed outside the diff and raised as a Lead.

A finding's severity changes only through a contest with evidence.
An escalated finding, or a contest without cited evidence, blocks an agent-recorded PASS.

Save the complete report under `.spade/reviews/` with a clear name.
For Delivery Review, include the base and head SHAs in the saved report.

Present the accepted blocking findings first with their dispositions, then any `not run` lens, unrequested items, pre-existing items with their Leads, and unconfirmed items.
Say plainly when no blocking problems survive verification.
Apply `/unslop` to report prose without changing locations, commands, evidence, or SHAs.
