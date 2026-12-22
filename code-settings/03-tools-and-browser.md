# Tools Claude can use

Everything here is Local only. These grant Claude extra senses and hands beyond reading files and running commands.

**Let Claude use the built-in browser**. The desktop app has its own browser pane (toggle it with Cmd+Shift+B) and Claude can drive it: open pages, read them, click, fill forms, take screenshots. It is separate from your Chrome, with its own logins. Great for checking a deployed site or reading docs. Risk: a web page can carry prompt injection, text that tries to instruct Claude, and a logged-in browser is a more valuable target. Each site needs your approval before Claude uses it, so the approval prompts are your protection; read them.

**Auto-open files Claude writes** (sub-setting of the browser). Not documented. Presumably opens HTML or image files Claude creates in the browser pane so you see them at once. Harmless and handy for HTML work.

**Keep cookies**. A cookie is a small file a website uses to remember you is logged in. Until quit means logins in the browser pane vanish when you close the app; the other option, Shared, makes every session and Cowork (Anthropic's desktop agent for non-coding tasks) use the same logins. The row's own text says this. Until quit is the safer choice: Shared leaves logins on disk where a session you forgot about can use them. Sign in fresh when needed.

**Allowed sites**. The list of sites you have permanently approved with "Always allow". Docs describe the three approval levels: Allow once, Allow for this session (up to 24 hours), and Always allow. Review this list occasionally and remove anything you do not recognise. Never approve a finance, banking or email site permanently.

**iOS Simulator**. Lets Claude run and view iPhone apps in Apple's simulator, in public beta for paid plans. Screenshots of the simulator are sent to Anthropic. If you do not build iOS apps, turn it off.
