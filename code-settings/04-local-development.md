# Local development

Settings for sessions that run on this Mac.

**Allow bypass permissions mode**. Makes "Bypass permissions" selectable as a permission mode. In that mode Claude runs commands and edits files with no prompts at all. The row warns of data loss, system corruption and data exfiltration (stealing data), for example through prompt injection. Anthropic's advice is to use it only inside a container or virtual machine you can throw away. For a solo developer with a laptop full of repos and credentials, keep it off. Auto mode (the automated checker) already removes most prompts and keeps a safety net.

**Archive inactive sessions**. Automatically archives sessions you have not touched for a set time. The docs do not describe it. The row notes uncommitted changes are kept for a limited time after archive. Never is safest; sessions are cheap to leave in the sidebar. If you pick a time limit, commit first.

**Worktree location**. Where worktrees go. Inside project means `<repo>/.claude/worktrees/`. Alternatives move them elsewhere, which keeps your repo folder clean. The catch with inside-project: a worktree is a full copy of the files sitting inside your repo, so add `.claude/worktrees/` to `.gitignore` or `git add .` may try to include it. Worktrees need a git repo. Files ignored by git (such as `.env`) are not copied into a worktree unless listed in a `.worktreeinclude` file, so a worktree session may fail on missing secrets.

**Use local sandbox in new sessions**. Runs Claude's shell commands inside an operating-system fence: they can write only to the project, and reach only approved network hosts. This blunts damage from a bad command or prompt injection. It is documented as not a perfect security boundary. Off by default. Worth turning on for repos handling anything sensitive, accepting that some tools (Docker, some builds) break inside it. Try it on one project with `/sandbox` first.

**Strict sandbox mode**. When a sandboxed command fails, Claude normally can retry it outside the sandbox with your approval. Strict mode forbids that retry entirely, so blocked commands stay blocked. Only meaningful once the sandbox is on. Turn it on only when you want a hard wall; expect some failures.
