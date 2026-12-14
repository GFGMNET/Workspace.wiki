# Known bugs

Bugs that were reported and confirmed by the maintainer — open ones and fixed ones (with the version that fixes them).
Before you report a bug, look here first: maybe it is already known.

**[→ All bugs on GitHub](https://github.com/GFGMNET/Workspace/issues?q=is%3Aissue+label%3Abug)**

## The list

<!-- list:start -->
| Issue | Reported | Status | What happened |
|---|---|---|---|
| [Update: black windows and a wait of about 10 minutes](https://github.com/GFGMNET/Workspace/issues/134) | 2026-12-08 | fixed | After Update now the app closes and a black window with no content appears, then a second black window that stays for about 10 minutes before the app starts … |
| [Update check reads only three version numbers — urgent fix 1.0.0.1 would not be offered](https://github.com/GFGMNET/Workspace/issues/123) | 2026-11-25 | fixed (v1.0 (Rust)) | Found 2026-11-25 while checking the version names for the 1.0.1 betas. |
| [Text features with layout: list have no search bar (search: true ignored)](https://github.com/GFGMNET/Workspace/issues/108) | 2026-11-24 | fixed (v1.0 (Rust)) | Found by the maintainer (2026-11-24): a new feature "Notes" with stores: markdown, layout: list, search: true showed no search bar. |
| [VS Code tab: sometimes black, sometimes "VS Code did not start" (port in use, os error 10048)](https://github.com/GFGMNET/Workspace/issues/104) | 2026-11-24 | fixed (v1.0 (Rust)) | Reported by the maintainer with beta 0.9.1.4: clicking VS Code sometimes shows a black window, sometimes "VS Code did not start" with *error could not start … |
| [Two 'Issues' features after updating (old github + new issue)](https://github.com/GFGMNET/Workspace/issues/99) | 2026-11-23 | fixed (v1.0 (Rust)) | Maintainer, 2026-11-23, beta 0.9.1.3: the Features list shows Issues twice — the old starter feature github (from 0.x) and the renamed starter feature issue,… |
| [Help & wiki still does nothing in the desktop app (0.9.1.3)](https://github.com/GFGMNET/Workspace/issues/98) | 2026-11-23 | fixed (v1.0 (Rust)) | Maintainer, 2026-11-23, beta 0.9.1.3: Help & wiki does nothing; the tray's Wiki entry works. |
| [Help & wiki (and other links that open a new window) do nothing in the 1.0 app](https://github.com/GFGMNET/Workspace/issues/82) | 2026-11-20 | fixed (v1.0 (Rust)) | Found by the maintainer while testing the 1.0 beta (2026-11-20): the side menu entry Help & wiki does not open. |
| [Ticket tab: project names with a dot show no tickets (category created again and again)](https://github.com/GFGMNET/Workspace/issues/79) | 2026-11-20 | fixed | Found by the maintainer with beta 0.9.1.1, project test9.11: a new ticket was created in GLPI, but the Ticket tab listed none. |
| [VS Code tab: Stop does not stop VS Code on Linux](https://github.com/GFGMNET/Workspace/issues/78) | 2026-11-19 | closed | Found by the plan check docs/plans/checks/vscode-check.js (run https://github.com/GFGMNET/Workspace/actions/runs/44516435790): on Linux, after POST /api/ide/… |
| [Chat: 'Always allow in this chat' still asks for every website in the same answer](https://github.com/GFGMNET/Workspace/issues/71) | 2026-11-18 | fixed (v1.0 (Rust)) | Found in the 0.9.0.5 test (WebFetch/WebSearch). |
| [Chat: leaving the page while Claude answers warns about unsaved changes and cuts the answer](https://github.com/GFGMNET/Workspace/issues/70) | 2026-11-18 | fixed (v1.0 (Rust)) | Found in the 0.9.0.5 test. |
| [1.0 beta: Claude CLI shown as disconnected after switching project](https://github.com/GFGMNET/Workspace/issues/67) | 2026-11-17 | fixed (v1.0 (Rust)) | Found in the 0.9.0 test. |
| [1.0 beta: opens the running 0.x app (same port) and its data folder](https://github.com/GFGMNET/Workspace/issues/66) | 2026-11-17 | fixed (v1.0 (Rust)) | Found in the 0.9.0 test. |
| [1.0 beta: window does not close with the X](https://github.com/GFGMNET/Workspace/issues/65) | 2026-11-17 | fixed (v1.0 (Rust)) | Found in the 0.9.0 test. |
| [Rust 1.0: Linux arm64 runner is shut down during the contract tests](https://github.com/GFGMNET/Workspace/issues/64) | 2026-11-16 | closed | The arm64 job of build-rust.yml (ubuntu-24.04-arm) is stopped with 'The runner has received a shutdown signal' about 12 s after the chat contract tests, twic… |
| [Explorer: pictures and downloads don't load (/api/fs/raw answers 404)](https://github.com/GFGMNET/Workspace/issues/63) | 2026-11-16 | fixed | Found by the new API contract tests (#50): /api/fs/raw was handled after the generic /api/ routes, which answer 404 first. |
| [VS Code tab shows a black/empty window (v0.5–v0.6.0)](https://github.com/GFGMNET/Workspace/issues/57) | 2026-11-16 | fixed | Reported on Windows with v0.6.0: the VS Code tab stays black. |
| [Chat: "use /login" although Claude CLI is signed in (until the app is restarted)](https://github.com/GFGMNET/Workspace/issues/48) | 2026-11-16 | fixed | Reported on Windows with v0.6.0: after signing in to Claude CLI, the chat in the app still said to use /login; after restarting the app it worked. |
| [claude mcp add workspace: "this name is reserved"](https://github.com/GFGMNET/Workspace/issues/37) | 2026-11-16 | fixed | The command shown on the home page, claude mcp add workspace --scope user -- "C:\ProjectWorkspace\ProjectWorkspace.exe" --mcp, fails in current Claude CLI: C… |
| [VS Code tab: Forbidden: missing or invalid connection token](https://github.com/GFGMNET/Workspace/issues/34) | 2026-11-16 | fixed | Reported on Windows with v0.5.0: the VS Code tab shows Forbidden: missing or invalid connection token. |
| [VS Code tab shows the Workspace app instead of VS Code](https://github.com/GFGMNET/Workspace/issues/33) | 2026-11-16 | fixed | Reported on Windows: the VS Code tab opens the Workspace app inside the frame instead of VS Code. |
| [VS Code tab blank: browser blocks the embedded VS Code](https://github.com/GFGMNET/Workspace/issues/30) | 2026-11-16 | fixed | Reported by the user after testing v0.3.0 on Windows: the *VS Code* tab stays empty because the browser refuses to show VS Code inside the app (the browser b… |
| [start.bat: browser opens before the server is ready (site can't be reached)](https://github.com/GFGMNET/Workspace/issues/14) | 2026-11-13 | fixed | Reported by the user testing v0.1 on Windows. |
| [Typo keys from the original example (knowlege, skils) not recognised](https://github.com/GFGMNET/Workspace/issues/8) | 2026-11-13 | fixed | Found while testing v0.1 and fixed in cbcf8b6. |
| [Tab counts not updated after adding items](https://github.com/GFGMNET/Workspace/issues/7) | 2026-11-13 | fixed | Found while testing v0.1 and fixed in cbcf8b6. |
| [Invalid YAML partly accepted, features silently lost](https://github.com/GFGMNET/Workspace/issues/6) | 2026-11-13 | fixed | Found while testing v0.1 and fixed in cbcf8b6. |
| [Editor re-opens after saving a new page](https://github.com/GFGMNET/Workspace/issues/5) | 2026-11-13 | fixed | Found while testing v0.1 and fixed in cbcf8b6. |
| [Org chart: initials in avatars invisible](https://github.com/GFGMNET/Workspace/issues/4) | 2026-11-13 | fixed | Found while testing v0.1 and fixed in cbcf8b6. |
| [Menu button visible on desktop](https://github.com/GFGMNET/Workspace/issues/3) | 2026-11-13 | fixed | Found while testing v0.1 and fixed in cbcf8b6. |

*As of 2026-12-14 — updated when an issue changes and once a day, newest first.*
<!-- list:end -->

Good to know:
- The maintainer decides whether a report is a bug or a hiccup ([[Known hiccups|Known-hiccups]]).
- A fixed bug is in the version shown in brackets. Serious bugs get an urgent fix version (e.g. 1.0.1.1).
- Found a new bug? Report it as an issue on GitHub: what you did, what happened, Windows 11 or Linux.
