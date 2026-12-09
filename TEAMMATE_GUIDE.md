# Teammate Guide (for Git beginners)

Follow this once at the start, then use the "Every task" section each time.

## One-time setup

1. **Install Git**: https://git-scm.com/downloads (accept the defaults).
2. **Install Node.js (LTS)**: https://nodejs.org
3. **Install VS Code**: https://code.visualstudio.com
4. **Tell Git who you are** (use the same email as your GitHub account). Open a terminal and run:
   ```
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```
5. **Accept the invitation** to the repo (check your email or GitHub notifications).
6. **Clone the repo**: on the repo page click the green **Code** button, copy the HTTPS link, then:
   ```
   git clone <the-link-you-copied>
   cd <repo-folder>
   code .
   ```
   Git will ask you to sign in to GitHub the first time. Follow the browser prompt.
7. **Install and run**:
   ```
   npm install
   npm run dev
   ```
   Also install the VS Code extensions **ESLint** and **Prettier**, and turn on "Format on Save".
8. Copy `.env.example` to `.env` and fill in the values from the team lead.

## Every task (the loop)

1. Decide what you want to work on (nothing is assigned yet). Pick something small you can finish in a session and tell the group chat so two people don't build the same thing.
2. Get the latest code:
   ```
   git switch main
   git pull
   ```
3. Create your own branch (never work directly on `main`):
   ```
   git switch -c feature/short-name
   ```
   Examples: `feature/scan-page`, `fix/quiz-score-bug`.
4. Write code. Save often. Run `npm run lint` before committing.
5. Commit small, working pieces:
   ```
   git add .
   git commit -m "Add URL length check to scanner"
   ```
   In VS Code you can do the same in the **Source Control** panel (the branch icon on the left): type a message, click **Commit**.
6. Push your branch:
   ```
   git push -u origin feature/short-name
   ```
7. **Write a short documentation note** before you push: copy `docs/notes/_TEMPLATE.md` to `docs/notes/feature-short-name.md` (same name as your branch, with `-` instead of `/`), fill it in, and commit it. Then push (step 6 command) and on GitHub click **Compare & pull request**. Fill in the template and mention your note.
8. A teammate reviews it. Fix any comments by committing and pushing to the same branch. The PR updates automatically.
9. After approval, the PR is merged (squash). Then go back to step 2 for your next task.

## Test commit (do this first)

1. Create a branch `test/<your-name>`.
2. Add your name to `CONTRIBUTORS.md`.
3. Commit, push, open a PR, and ask someone to approve it.

This confirms your access works before real work starts.

## If something goes wrong

- **"Merge conflict"**: see the section in [CONTRIBUTING.md](CONTRIBUTING.md). Ask in the group chat before you panic.
- **"You are not allowed to push to main"**: that is intended. Make a branch and open a PR.
- **Committed a secret (key/password)?** Tell the team lead **immediately**. Do not just delete it in a new commit; the key must be rotated.
- **Stuck?** Don't run commands you don't understand (especially `git push --force` or `git reset --hard`). Ask the team lead.
