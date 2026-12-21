---
name: code-change-analysis
description: Analyzes git changes (staged, unstaged, untracked, and commits on the branch since a base ref, main by default) to report affected components, risks with severity, and recommended tests, backed by evidence. Use before review, commit, or opening a PR, or when asked "what does this change affect?".
argument-hint: "[base-ref]"
allowed-tools: Read, Grep, Glob, Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git show:*), Bash(git merge-base:*), Bash(git rev-parse:*)
---

# Code change analysis

## Read-only rules
- Never edit, create, or delete files, including reports.
- Run only the git read commands listed in `allowed-tools`. Never run
  commands that change the repository or working tree (add, commit,
  checkout, stash, reset, restore, merge, rebase, push, clean) or any
  npm/test command.
- Use CLAUDE.md as the source for layout, rules, and commands. Refer to
  it; do not restate it.

## Base reference
`BASE` is the first argument ($ARGUMENTS) if one is given, otherwise `main`.
Check it with `git rev-parse --verify BASE`. If it does not resolve, stop
and report the error. Do not fall back to another ref.

## Procedure
1. Collect every change source, and label each finding with the source it came from:
   - Branch commits: `git log --oneline BASE..HEAD`, `git diff BASE...HEAD`
   - Staged: `git diff --cached`
   - Unstaged: `git diff`
   - Untracked: `git status --porcelain --untracked-files=all`. Read
     each relevant untracked file in full with Read: source, tests,
     specs, contracts, config, and agent or skill definitions. Skip
     build output, dependencies, databases, logs, and gitignored
     reports, and list the skipped files by name.
   If a source is empty, say so in the report.
2. Map each changed file to a component using the CLAUDE.md layout.
3. Consult other files only when the diff calls for it:
   - API routes, request/response shapes, or types changed → compare
     against contracts/openapi.yaml and contracts/types.ts.
   - Behavior covered by a feature changed → read that specs/<feature>.md
     and its acceptance criteria.
   - Tests changed, or behavior changed without test changes → check
     the co-located `*.test.ts(x)`, tests/e2e, tests/plans.
   - DB schema code changed → check backward compatibility as CLAUDE.md requires.
4. Rate each risk:
   - **blocker**: contract drift, schema breaks existing DB files, an AC
     regresses, a test assertion is weakened, /contracts edited by a
     non-architect.
   - **high**: changed behavior with no test, an error response from the
     contract left unhandled.
   - **medium**: config, port, proxy, or env default changes; risk to
     other components.
   - **low**: naming, style, dead code.
5. Base every claim on evidence: a `file:line` or a quoted diff line.
   Drop any claim you cannot cite. If you need a fact you cannot
   verify, write it as an open question.

## Report format (fixed, always in this order)

Title: `# Change analysis: <current branch> vs <BASE>`, using the ref as
given (e.g. `vs main`, `vs origin/release-2`).

### 1. Summary
Branch, base (BASE and its short SHA), change sources with file counts,
components touched.

### 2. Affected components
| Component | Files | Source (branch/staged/unstaged/untracked) |

### 3. Risks
| Severity | file:line | Evidence | Impact |
Sort by severity. Write "None found" if empty.

### 4. Contract & spec compliance
"Not applicable", "Compliant", or a list of mismatches with evidence.

### 5. Recommended tests
| AC / area | Level (unit/api/e2e) | Scenario | Command |
Take commands from CLAUDE.md.

### 6. Open questions
Unverifiable assumptions, or "None".
