# Agent notes

Read [README.md](README.md). This repository is public, and pushing `master` publishes the site.

## How to ship
1. Test: `npm test` (in a new worktree, `npm ci` first).
2. Look: `npm run serve -- -p <free port>`. Open the changed pages in a hidden browser, 412 px wide.
   Look at the screenshot and the console.
3. Commit in a worktree, merge into `master`, then push. The site updates about a minute later.
