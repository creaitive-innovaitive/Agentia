# Sessions and personalisation

The first block of the page. Each entry says what the row does and what to pick.

**Personal instructions** (Local only, Edit button). Almost certainly a place to write standing instructions that load into every local session, which is also what a `~/CLAUDE.md` file does. The docs describe the CLAUDE.md file but not this row by name, so confirm by clicking Edit and seeing which file opens. Instructions are context, not rules: Claude usually follows them but nothing enforces them. Anything that must always happen (never push to a certain repo, say) belongs in a hook, which is a later module.

**Auto memory**. Claude writes short notes about you and your projects to a folder on this Mac and reads them at the start of later sessions; the first 200 lines or 25KB of the index file `MEMORY.md` load. This is how it remembers preferences between sessions. Leave it on. Risk: notes can go stale or be wrong, so skim them occasionally (the `/memory` command opens them). The CLI and desktop app share the same notes for a repo.

**Output style**. Changes how Claude writes: built-in alternatives include Concise, Explanatory and Learning. Explanatory and Learning produce longer replies and teach as they go, which is useful for learning but costs tokens. Default is right for everyday work. Consider Learning for a dedicated study session, then switch back.

**All settings** (Local only, Edit). Opens the raw `settings.json` file, a JSON file holding every Claude Code option, including ones with no switch on this page (permission rules, hooks, environment variables). JSON is much like Python dictionaries and lists in a text file. A broken comma stops the file loading, so edit carefully. Files closer to a project override your user-level one, and an organisation's managed settings override everything.

**Branch prefix**. Branches Claude creates in a worktree are named `claude/something`. The default-looking `claude` keeps Claude's branches are easy to spot and delete. Low risk.

**Label sessions by status**. Tags each session in the sidebar (working, waiting for you, done). The row notes it "adds a little to your usage", presumably because Claude makes a small extra request to decide the label. Not documented beyond that. Worth keeping while you juggle several projects; turn it off if usage becomes a concern.

**Default transcript view**. How much of Claude's work shows in the conversation. Normal hides most tool calls; Thinking shows its reasoning; Verbose shows every tool call and file read, which is noisy but the best way to learn what Claude actually does. Focus is not in the docs; it is presumably a minimal view. The view can also be changed per session from the menu, and Ctrl+O cycles modes. Try Verbose for a week as part of learning.

**Code theme and font** (Open Appearance). A shortcut to Settings > Appearance. Cosmetic.

**Import from another editor** (Open). Not documented. Likely imports sessions or settings from another tool such as the CLI or an editor extension. Unconfirmed; click it once to see.

**Claude Code sign-ins** (Open Account). A shortcut to your account page, where you manage which logins Claude Code uses. The docs only cover this indirectly (organisations can force a login method). If Claude Code shows 403 or authentication errors, this is where to look first.

**Dynamic workflows** (Local only). Lets Claude write a small script that launches many sub-agents (separate Claude instances) at once on a big task. Fast for large jobs, but the row warns it draws down your usage faster, because each agent consumes tokens in parallel. Keep it off until you have a specific large job, such as auditing a whole repo, and turn it on for that.

**Prompt suggestions** (Local only). After each reply Claude may show a grey suggested next prompt; Tab or Right arrow accepts it, Enter sends. Each suggestion is a background request that adds a little usage. Useful for learning what to ask next. Turn off if you are near your usage limit.

**Summary and next steps** (Local only). Produces the short recap and suggested next-step buttons at the end of a turn, the box you see under Claude's last message. Keep on. If the recap annoys you this is the switch.

**When you ask for an unrelated task** (Local only). When you ask for something unrelated to the current session, Claude can offer to move it to a new session, do it here, or decide itself. Not documented. Ask me is the safe default, since a wrong guess either bloats one session or splits context you needed.
