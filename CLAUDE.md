# Working on Sif

Sif is an offline notes app in one file, `index.html`, served by GitHub Pages from `main`. Anything on `main` is live.

## Workflow

1. Start every change on a new branch from the latest `main`. Never commit directly to `main`.
2. Build it, test it, and push only that branch.
3. Say what changed, with a screenshot if it affects the look. Then wait.
4. Merge into `main` and push only when the owner says "publish". Approval covers what is on the branch at that point, not later changes.
5. Follow-up requests before publishing go on the same branch.

## Rules

- Raise `VERSION` in `sw.js` whenever a served file changes, or installed copies won't update.
- Notes already saved on a phone must still load after any change, both unlocked and password-locked. Test with data in the old format.
- Never put real notes, backup files or personal details in this repository. It is public. Use made-up sample data in tests and screenshots.
