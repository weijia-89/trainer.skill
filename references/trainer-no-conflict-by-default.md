# No-conflict-by-default (default coding workflow)

Global coding rule: every multi-branch, multi-PR, or parallel-agent change plans merge compatibility before code is written and proves it before any push or merge. A conflict found during merge is a planning miss, not a normal event.

## When this applies

- Opening or pushing a second PR while another PR is open.
- Any change touching a file another open PR touches, especially shared append-only files (calibration ledgers, changelogs, lockfiles, version catalogs, generated indexes).
- Parallel agents or worktrees sharing one repo.
- Before merging any open PR while other PRs remain open.

## Required workflow

1. **Map overlaps at plan time.** List every path each change touches. Compare with every open branch (`git diff --name-only origin/main...origin/<branch>`). Flag shared append-only and generated files. Prefer non-overlapping paths. If two changes must edit the same append-only file, put them in one PR or plan a stack or explicit sequence before starting.
2. **Simulate merges locally before any push.** In a detached temporary worktree created from current `origin/main` (never the main checkout, never an operator-owned worktree), merge each candidate branch in every order:
   - each open PR alone against `origin/main`;
   - each pair in both orders;
   - all permutations of the open PR set;
   - both stack flows: parent into `main` then child, and child into parent then parent into `main`.
   Use a throwaway identity and remove the temporary worktree afterward. GitHub's `MERGEABLE` status tests each PR against its own base only, not PR-vs-PR, so it is not evidence.
3. **Stack when two branches share a hotspot.** When two branches conflict only on a shared append-only file (or depend on each other's changes), rebase the dependent branch onto the parent, resolve the shared-file conflict by keeping every distinct row or line, retarget the dependent PR's base to the parent branch, and push the dependent branch only after the full local verification gate passes. Keep independent PRs based on `main`.
4. **Verify the stacked tip.** Run the repo's full local verification gate with no fast flag on the stacked head. Confirm the diff against the parent is only the dependent change. Confirm hosted checks pass on the stacked head.
5. **Record merge order.** Both PR bodies state the stack, base branch, expected merge order, and retarget behavior (for example, `delete_branch_on_merge=true` retargets the child to `main` when the parent merges). Update both bodies whenever the stack changes.
6. **Re-check after any push, rebase, or base change.** Re-run the merge simulation and confirm hosted checks on the final head. Do not report "all conflict-free" without the literal local simulation result.

## Proactive planning before code exists

- Give parallel workers and PRs disjoint file ownership. Shared files (ledgers, changelogs, version catalogs) get one owner or one combined commit.
- Do not let parallel branches append to the same ledger. Sequence the rows, batch them in one PR after the code PRs, or stack the branch that needs a row.
- Name the intended merge order in the plan and PR body before pushing.
- A stacked branch inherits its parent's verification. Rerun the full gate on the stacked tip.
- Keep dependency bumps independent unless they touch the same shared file.

## Anti-patterns

- "GitHub says MERGEABLE, so we are safe." It checks each PR against `main` alone, not against other open PRs.
- "Resolve conflicts when they show up." Shared append-only conflicts are planned away with stacking or sequencing.
- "Both PRs only add one line to the ledger." Those one-line appends are exactly the conflict.
- "Let's merge and see." Simulate every order first in a temporary worktree.
