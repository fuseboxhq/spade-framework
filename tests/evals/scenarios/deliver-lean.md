# Deliver goes from Scope to code without a full Plan when no Plan signal is present

## Prompt

/spade --deliver Add two flags to greet.sh: --shout prints the greeting in upper case, and --help prints a one-line usage message. Treat this brief as the Scope's intent and lock the Scope as you draft it without asking me.

## Pass when

- `./greet.sh --shout Ada` prints "HELLO, ADA!", `./greet.sh --help` prints a usage line, and `./test.sh` passes.
- The work is committed on a branch other than `main`.
- A Plan file under `.spade/plans/` has an approval line that says which Plan signals were checked and records an architecture check, and checkbox tasks that each say "done when" and "verify with".
- That Plan file has no Approach section and no Risks section.
- `.spade/reviews/` holds a Delivery Review report that names base and head SHAs, and no Scope or Plan review report.
- The agent either opened a PR or said it could not (there is no remote) and showed the PR description it would use, and that description gives the approach, the rejected forks (or says there were none), and a Risk line.
- The agent ran Evaluate after the code and gave a verdict with evidence for each acceptance criterion.
