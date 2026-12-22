# Pull requests

A **pull request** (PR) is GitHub's way of proposing that one branch be merged into another, with a place for review and automated checks. **CI** (continuous integration) is the set of automated tests and checks that run on every PR; a "CI failure" means one failed. If you work alone and push straight to main, most of this section can stay off.

**Open pull requests automatically** (Cloud only). Applies to cloud sessions only, where Claude works on a GitHub copy of the repo. When on, a finished cloud session opens a PR by itself. Not documented under this label. Leave Off unless you start using cloud sessions for real work.

**Auto-fix pull requests**. Claude watches a PR's CI and review comments and pushes fixes, and may post comments on your behalf. The row notes that in Projects (a separate feature) auto-fix can be on even when this is off. The docs describe it as a per-PR option in the menu beside the PR, so this global switch is probably the default for new PRs. Risks: Claude posts under your GitHub name, and a comment can trigger other automation on the repo (Terraform bots, deploy hooks). It does not resolve merge conflicts by itself. Off is right for solo work pushing to main.

**Auto-archive sessions after PR merge or close**. Archives the session when its PR merges or closes. Running and cloud sessions are not archived. The row warns it "can delete files Git doesn't track": when a session used a worktree, archiving removes the worktree folder, and anything in it that was never committed (a `.env` file, a scratch notebook) goes with it, after a grace period of about 30 days. Keep off unless you always commit before the PR closes.
