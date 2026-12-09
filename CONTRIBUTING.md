# Contributing

## Workflow

- `main` is protected and must always work. Nobody pushes to it directly.
- One task = one branch = one Pull Request (PR). We are not assigning Issues for now: choose what you want to work on and tell the team chat. Review and discussion happen afterwards.
- **Every branch includes a short documentation note** at `docs/notes/<branch-name-with-dashes>.md` (copy `docs/notes/_TEMPLATE.md`) before it is pushed.
- Branch names: `feature/<name>`, `fix/<name>`, `docs/<name>`.
- Keep commits small and messages clear (`Add quiz score summary`, not `changes`).
- Keep PRs small: aim for under ~300 changed lines so they can be reviewed properly.
- Every PR needs **1 approval** and passing checks (CI) before merging. You cannot approve your own PR.
- Reviewers: pull the branch and run it if the change affects behaviour. Leave comments that are specific and kind.
- Merge method: **squash and merge**.

## Rules for using AI tools

AI is allowed and encouraged, but **you are responsible for every line you commit**.

1. **Review and run all AI-generated code** before committing. If you can't explain it, don't commit it.
2. **Never paste secrets into an AI tool or commit them**: API keys, passwords, tokens, `.env` files, Supabase `service_role` keys.
3. **Ask for small changes** so PRs stay reviewable. Avoid "rewrite the whole app".
4. **Use the shared formatter/linter** (`npm run format`, `npm run lint`) so style stays consistent.
5. **Disclose AI use in the PR** by ticking the checkbox in the PR template (and note what it helped with), if the course requires it.
6. Paste [CONTEXT.md](CONTEXT.md) into your AI tool at the start of a session so it follows our structure and conventions.

## Secrets and environment variables

- Real values live only in your local `.env` (git-ignored). `.env.example` lists variable names with **no values**.
- Variables starting with `VITE_` are bundled into the browser app, so they are **public**. Only the Supabase URL and anon key belong there.
- The Supabase `service_role` key must never be in the repo, in a `VITE_` variable, or in front-end code.
- If a secret is committed by mistake: tell the lead right away. The key gets rotated; deleting the file is not enough because Git history keeps it.

## Resolving a merge conflict

A conflict means two people changed the same lines. To fix it on your branch:

1. `git switch main && git pull`
2. `git switch your-branch`
3. `git merge main`
4. Git lists the conflicted files. Open each one; you'll see:
   ```
   <<<<<<< HEAD
   your version
   =======
   their version
   >>>>>>> main
   ```
   Decide what the final code should be, delete the marker lines, and keep the right code. (VS Code shows "Accept Current / Incoming / Both" buttons.)
5. `npm run lint` and `npm run dev` to check it still works.
6. `git add .` then `git commit` (the default message is fine), then `git push`.

To avoid conflicts: pull `main` often, keep branches short-lived, and don't reformat files you aren't working on.
