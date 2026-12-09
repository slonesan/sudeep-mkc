# Team lead checklist

## Setup order
1. Create the repo on GitHub (README, Node `.gitignore`). Decide private/public; for private repos, branch protection on a free account needs GitHub Pro (Student Developer Pack).
2. Clone it. Copy this kit's files into the repo root.
3. Scaffold the app in the same folder:
   ```
   npm create vite@latest . -- --template react-ts
   ```
   (If asked about a non-empty folder, choose to ignore existing files and continue.) Then:
   ```
   npm install
   npm install @supabase/supabase-js
   npm install -D prettier
   ```
4. In `package.json` add scripts: `"format": "prettier --write ."` and `"format:check": "prettier --check ."`.
5. Create the empty folders in `src/` (`pages`, `components`, `lib/detection`, `data`, `services`, `types`), adding a `.gitkeep` file to each.
6. `npm run lint`, `npm run format`, `npm run build` must all pass. Then commit and push this starter to `main`. Do this **before** enabling protection.
7. Invite collaborators: Settings → Collaborators.
8. Enable protection: Settings → Branches (or Rules → Rulesets) → add rule for `main`:
   - Require a pull request before merging, **1 approval**
   - Dismiss stale approvals when new commits are pushed
   - Require conversation resolution
   - Require status checks: select **check** (appears after CI has run once)
   - Block force pushes and deletions
9. Skip Issues for now. Let teammates choose their own tasks, build, and review together later. Introduce Issues once everyone is comfortable with branches and PRs.
10. Send teammates the repo link and ask them to follow TEAMMATE_GUIDE.md, including the test PR.

## Weekly
- Review and merge open PRs; ask authors to merge `main` into stale branches.
- Ask in the team chat who is working on what, and check that every merged PR includes its `docs/notes/` file.
- Confirm `main` builds and CI is green.
- Check for committed secrets if anything looks off.
