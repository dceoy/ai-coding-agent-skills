---
name: no-comment
description: Delete comments from a diff or chosen files, and fix or encode what they were apologizing for. Use when asked to remove, audit, or clean up code comments.
---

# No Comment

Code should explain itself. Delete every comment unless it meets an exception below, and treat a comment that explains surprising code as a problem in the code.

## Scope

Use the files or diff the user names. Otherwise, use the current diff against the default branch, including staged, unstaged, and untracked files; in that case judge only comments the diff adds or changes. Do not edit generated or vendored files.

## Keep

- Legal and license headers.
- Public API contract documentation.
- Non-obvious behavior forced by an external dependency, platform, vendor, or protocol that the repository cannot change.
- Issue or RFC links for constraints code cannot express.
- Suppressions for style-only or demonstrably faulty rules, including formatter ignores.
- Directives that change how code is built or run, such as shebangs, encoding lines, build tags, and pragmas.

Keep a comment under an exception only if the claim holds on a live code path. Trace the named symbol or call, or check history, instead of trusting words such as `IMPORTANT` or `do not remove`. If the exception is still unproven, delete the comment.

## Workflow

1. **Classify:** Read each comment in scope with its surrounding code, then mark it keep or delete. Delete narration, section banners, commented-out code, and justifications for workarounds.
2. **Find the guilty code:** For each deleted comment that hid a surprise in the repository's own code, name the symbol and the cause. A suppression that hides a correctness or safety error is always such a case: remove it and fix the error.
3. **Fix the root cause:** Make the smallest change in scope that makes the comment unnecessary, such as deleting a dead path, renaming, extracting, retyping, or using the intended API, and remove the workaround it named. Do not add guards that only treat symptoms. If the fix needs a redesign or falls outside the scope, report it as open instead.
4. **Encode constraints:** For a warning such as `do not change` about internal code, offer the cheapest enforcement: a type, runtime check, test, or lint rule. Implement it after the user approves (or already asked for it), verify it, then delete the comment. Until then, keep the warning and report the constraint as unenforced.
5. **Verify:** Run the repository's tests, linters, type checks, and builds that cover the changes. Review the diff for unintended code edits and wrongly deleted exceptions.

## Output

Report the number of comments deleted, comments kept and why, code fixes, constraints encoded or still unenforced, verification results, and root causes left open.
