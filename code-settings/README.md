# Code settings

The Claude desktop app has a Code tab for running Claude Code, an AI agent that reads and edits files and runs commands on your machine. Settings > Code controls how it behaves. This module covers the rows on that page, in page order.

Start with the [cheat sheet](cheat-sheet.md) if you only want the recommended values.

| File | Section of the page |
|---|---|
| [01-sessions-and-personalisation.md](01-sessions-and-personalisation.md) | Personal instructions through "When you ask for an unrelated task" |
| [02-pull-requests.md](02-pull-requests.md) | Pull requests |
| [03-tools-and-browser.md](03-tools-and-browser.md) | Tools Claude can use |
| [04-local-development.md](04-local-development.md) | Permissions bypass, archiving, worktrees, sandbox |
| [05-remote-control-and-folders.md](05-remote-control-and-folders.md) | Remote Control, phones, folders |
| [06-cloud-and-sleep.md](06-cloud-and-sleep.md) | Cloud sessions on this computer, sleep, cloud environments |

## Terms used throughout

A **session** is one conversation with Claude Code tied to a folder. **Local** sessions run on your Mac; **cloud** sessions run on Anthropic's servers against a copy of your GitHub repo. Badges on the page say which: "Local only" and "Cloud only".

A **permission mode** decides how often Claude must ask before editing files or running commands. **Auto mode** lets an automated checker approve or block calls instead of you. **Bypass permissions** skips the checks entirely.

A **git worktree** is a second checkout of the same repo in another folder on its own branch, so Claude can work without touching the files you are editing. **Sandboxing** runs Claude's shell commands inside an operating-system fence that limits which files and network hosts they can reach. **Prompt injection** is text hidden in a web page, file or email that tries to give Claude instructions; most of the risky switches below matter because of it.

## Unconfirmed

Some rows at the very top or bottom of the page may be missing. The docs do not describe these rows by their on-screen label, so their behaviour is inferred from the label text and flagged in each file: Personal instructions, Label sessions by status, the Focus transcript view, Code theme and font, Import from another editor, Summary and next steps, When you ask for an unrelated task, Open pull requests automatically, Auto-open files Claude writes, Allowed sites, Archive inactive sessions, Max sessions, Allow sessions with no folder, Let cloud sessions use this computer, Keep computer awake, and the phones list.
