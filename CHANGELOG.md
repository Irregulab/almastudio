# Changelog

All notable changes to AlmaStudio. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

Each version's section is published as its GitHub release notes, and a
release cannot be cut without one.

## [Unreleased]

## [1.13.3] - 2026-12-17

### Changed

- The Files panel shows gitignored files and folders too, slightly dimmed,
  instead of hiding them; the file filter finds them as well. The
  "Respect .gitignore" setting is gone: the eye button, which shows or
  hides dot files, is the only filter left.

## [1.13.2] - 2026-11-27

### Added

- Messages can be pinned above a terminal. Hovering a request in a Claude
  Code tab shows a pin button at its right, and text selected in any
  terminal can be pinned the same way. The latest pin stays in a bar above
  the terminal and the others are in a list under it; clicking one scrolls
  back to it, paging through Claude Code's fullscreen view when it has to.
- The requests sent from a Claude Code tab are listed in the same bar,
  newest first, with a search box. Each one can be shown in the
  conversation, pinned, put back in the prompt to be sent again, or copied.
  The list starts with the first request sent after the tab is started by
  this version.
- A Claude Code conversation that starts over, after `/clear` or on a fresh
  start, takes its pins and its list of requests with it; one that is
  resumed or compacted keeps them.

## [1.13.1] - 2026-11-25

### Added

- A Claude Code tab's menu can switch it between Claude's standard view and
  its fullscreen view. Fullscreen passes the mouse on to Claude Code, which
  the buttons under pictures, videos and documents it shows (View, Save to
  Downloads, Original and Updated) need to answer clicks. The switch restarts
  into the same conversation and is remembered for new tabs.

## [1.13.0] - 2026-11-18

### Added

- Files dragged in from Finder, Explorer or another app can be dropped on the
  Files panel to copy them into a folder: onto a folder row, onto a file
  (its folder), or onto the empty space for the top folder. The target is
  outlined while you drag. A name that is already taken is never overwritten:
  the copy is called `name copy.ext`, then `name copy 2.ext`.

### Fixed

- The Files panel now shows a folder that something else creates, such as a
  `build` folder made by a script, without a restart. Folders like `build`,
  `dist` and `.gradle` were ignored by the watcher altogether; now only what
  happens inside them is.

## [1.12.2] - 2026-11-12

### Fixed

- The app no longer freezes after an OpenCode tab goes quiet. Since 1.12.0,
  once OpenCode had printed for 20 seconds or more and then stopped, the
  next key press or window resize could hang AlmaStudio until it was
  force-quit.

## [1.12.1] - 2026-11-04

### Fixed

- Claude tabs come back from a restart on the conversation they were on.
  A tab in a project you did not open during a run used to start a new
  session the next time, and so did a tab where Claude Code had started
  background sessions.
- Background sessions that Claude Code starts from a tab no longer show up
  as that tab's prompts and notifications, so the companion app no longer
  says a tab is waiting on a prompt that is not on its screen.

## [1.12.0] - 2026-11-02

### Added

- Agents can be answered from the companion app's notifications on an iPhone
  or Apple Watch, without opening the app: Allow or Deny a permission prompt,
  or Reply to an agent that finished or is waiting. The notification says what
  the permission is for, such as `Bash: git push`. An answer is typed into the
  tab only if it still waits on that prompt; a late one is refused, and the
  app says so.
- The companion app shows big arrow keys, Esc and Choose when an agent waits
  on a menu, such as a permission prompt or a question with options, with
  the options as buttons that move the highlight. A new key bar button shows
  the arrow keys at any time.

### Fixed

- Swiping in the companion app scrolls agents with a full-screen UI, which
  used to ignore it.

## [1.11.0] - 2026-11-02

### Added

- An open file follows the disk while you look at it, so an agent's edits
  appear as they are made and your place in the file stays put. Unsaved edits
  are left alone. It goes with the "Watch the filesystem for changes" setting.
- The file editor highlights well over a hundred languages, loaded as needed.
  Go, Kotlin, C#, Ruby, Swift, shell, TOML, INI, Lua, Dockerfile and many more
  used to open as plain text there, and Vue, Sass, SCSS and Less now have
  grammars of their own. Makefiles are coloured as shell; GraphQL stays plain.
- A word wrap button in the file toolbar, for Markdown, JSON and logs with
  long lines. The choice applies to every file and is remembered.
- A file with unsaved edits says so when it changes on disk, with a "Changed
  on disk" chip, rather than leaving you to find out on saving.
- Files over 2 MB show their start, read-only, instead of only a notice, so a
  large log or data file can be looked at without leaving the app. A large
  binary file now says it is binary.
- Video (MP4, M4V, MOV, WebM, OGV) and audio (MP3, M4A, AAC, WAV, FLAC, OGG,
  Opus) open in a player instead of "binary file". TIFF, HEIC and JFIF images
  join the image viewer where the system can draw them.
- Changed images, video and audio show the file itself in the diff and in
  Review, instead of "binary file". A commit's own change still shows no
  preview, since only the working copy is on disk.

### Fixed

- A file tab shows what is on disk when you come back to it. If an agent had
  changed the file in the meantime, the tab kept the old text, marked it as
  unsaved, and saving replaced the agent's work without asking. Your own
  unsaved edits are still kept, saving them still asks first, and Revert now
  goes to what is on disk rather than to the text you started from.
- A file deleted while open stays on screen, marked "Deleted from disk",
  instead of giving way to an error that also hid any unsaved edits. Saving
  them brings the file back, and the tab follows it if something else does.
- The language shown above a file is the one colouring it. It came from a
  separate list, so TOML said "ini", Scala said nothing, and GraphQL was named
  while staying plain.
- Saving a file keeps its line endings. Any edit to a file using CRLF, as many
  do on Windows, turned every line to LF, so a one-line change showed up in git
  as the whole file. A file mixing the two gets the one it mostly uses.

## [1.10.0] - 2026-10-31

### Added

- The commit box can write the commit message for you. Turn it on in
  Settings → AI harnesses and pick Claude Code, Codex or OpenCode; a ✦
  button then appears in the message box. The harness runs out of sight
  with its own login, so no API key is needed, and describes what Commit
  would take — the staged changes, or every change — in the style of the
  repository's recent commits. A band of colour runs round the box while it
  writes.

## [1.9.7] - 2026-10-29

### Fixed

- On Windows, Claude Code tabs start. They stopped at once with "argument
  contains characters unsupported by the Windows shell wrapper", so Claude
  Code could only be run by typing `claude` in a terminal tab. A harness
  installed as an `.exe` is now started directly rather than through
  `cmd.exe`, which could not pass its arguments on.
- On Windows, Ctrl+C copies the selected text and Ctrl+V pastes in
  terminals, as in Windows Terminal. With nothing selected, Ctrl+C still
  interrupts the program; with no text to paste — an image, say — Ctrl+V
  still reaches it, so Claude Code can attach the image.
- Pasting with the right mouse button no longer pastes twice in Claude Code.
  When Claude Code reads the mouse it pastes on a right click itself, so the
  terminal now leaves the click to any program that reads the mouse. On
  Windows and Linux, hold Shift to paste with the terminal instead.
- On Windows, coming back to AlmaStudio with Alt-Tab or from the taskbar
  lets you type in the terminal you were using right away. The window took
  the keyboard focus back but never passed it on to its contents, so what
  you typed went nowhere until you clicked in the window.

## [1.9.6] - 2026-10-25

### Added

- A click in Claude Code's prompt moves the cursor there, as the mouse does
  in Codex and OpenCode, instead of only by the arrow keys. It works across
  lines and long lines that wrap; dragging still selects text. It can be
  turned off in Settings → Terminal.

## [1.9.5] - 2026-10-20

### Added

- A file dragged in from outside — a screenshot, say — opens the project or
  tab it is held over for a moment, as folders do in Finder. A fill sweeps
  across the target while it waits; once it opens, carry on to one of its
  terminals and drop the file there, without starting the drag over.

## [1.9.4] - 2026-10-20

### Fixed

- The companion app could stop reaching the computer through the relay
  after the computer changed network or IP address, while notifications kept
  arriving. The computer now notices a relay connection that has gone quiet
  and reconnects within a minute.

## [1.9.3] - 2026-10-16

### Added

- Terminals show images drawn with the kitty graphics protocol, the way
  Claude Code draws them. Screenshots, mockups and videos that Claude makes
  can now be seen inline in a Claude tab, for example with the
  [show-your-work](https://github.com/iamumeransari/claude-show-your-work)
  plugin, which we recommend: it shows Claude's visual work right in the
  conversation. Install it from Claude Code with
  `/plugin marketplace add https://github.com/iamumeransari/claude-show-your-work.git#releases`,
  then `/plugin install show-your-work@iamumeransari`. Restart open Claude
  tabs to turn images on.

## [1.9.2] - 2026-10-15

### Added

- Find text in an open file with ⌘F (Ctrl+F on Windows and Linux), or with
  the new search button in the file's toolbar. In the source it opens the
  editor's find and replace; in a Markdown preview a find bar highlights
  every match and steps through them with Enter and Shift+Enter. The menu
  item is now just "Find…", since it works in terminals and files alike.

## [1.9.1] - 2026-10-14

### Fixed

- The companion app's relay now defaults to
  `wss://relay.almastudio.irregulab.com`, where it is live. The old default,
  `relay.almastudio.almaware.net`, never went online; a settings file that
  still holds it is moved to the new address on the next launch, while an
  address you typed yourself is left alone.

## [1.9.0] - 2026-10-12

### Added

- The terminal font is now chosen from a list in Settings → Terminal instead
  of typed by hand. The list shows only the fixed-width fonts installed on
  the computer, so a font that is missing or would break the terminal's
  grid can no longer be picked by mistake. A font set before this release
  stays selected; if it is no longer installed, it is marked as such.

## [1.8.2] - 2026-10-08

### Fixed

- On Windows, the Git panel no longer fills up with the same repository over
  and over when it cannot open a project's repository. It shows why the
  repository could not be opened instead.
- On Windows, pasting into a terminal with the right mouse button no longer
  pastes the text twice.
- On Windows, coming back to AlmaStudio with Alt-Tab puts the cursor back in
  the terminal you were using, instead of on its tab, so you can type right
  away.
- A long branch name in the repository list stays on one line, shortened
  with an ellipsis, instead of wrapping onto several.
- A worktree or submodule beneath a project folder is now listed among its
  repositories.

## [1.8.1] - 2026-10-07

### Added

- **Review of uncommitted changes.** "Review changes" in the Changes panel
  opens a repository's changes as a pull request reads: one file at a time,
  with arrows and J / K to move between files and N / P between hunks. Click
  a line number to comment on it, Shift-click for a range; each comment is a
  fix, a question or a nit. Mark files as viewed (V) to keep track — a file
  that changes afterwards asks for another look. Finishing the review (⌘↵)
  adds a general comment and sends everything to a running Claude Code,
  Codex or OpenCode tab, which is told to ask before acting on a comment it
  finds unclear or disagrees with. Comments are kept across restarts.

### Fixed

- A browser tab no longer sits in the wrong place when the app is zoomed in
  or out, or when its pane moves without changing size.

## [1.8.0] - 2026-10-04

### Added

- **Companion app for iPhone, iPad and Android.** Turn it on in Settings →
  Companion app and pair a phone by scanning a QR code; the computer asks
  before it lets a new device in, and paired devices can be removed at any
  time. Everything still runs on the computer: the app shows every project's
  terminals live and lets you type into them, with keys a phone lacks (Esc,
  Ctrl, Tab, arrows) and a sheet for writing longer prompts.
- From the phone, open a Claude Code, Codex, OpenCode or shell tab in any
  project, or start, restart, stop and close one. New tabs show up on the
  computer too.
- A terminal the phone is showing is sized for the phone's screen, and gets
  the computer's size back as soon as you type or click in it on the
  computer — or when the phone leaves it. A small badge on the terminal says
  while a phone has it.
- Reachable from anywhere, optionally, through the AlmaStudio relay. The
  connection is end-to-end encrypted on the local network and through the
  relay alike, so the relay only ever forwards data it cannot read.
- Notifications on the phone when an agent finishes a turn or is waiting for
  permission or input — from Claude Code's and Codex's own hooks — and an
  option to leave project names out of them.
- Files, Git changes and history with diffs, and search, each as a page of
  its own in the app, read-only and limited to the project's folders.

## [1.7.2] - 2026-09-23

### Changed

- Clicking a commit in the Git tab's history shows its files in a box pinned
  to the bottom of the panel, so the history keeps scrolling behind it instead
  of the files sitting after the last commit. A long file list scrolls inside
  the box.

## [1.7.1] - 2026-09-23

### Changed

- Markdown previews show images referenced with a relative path, as long as
  they sit inside the project folder.
- The Git sidebar and the Git Graph say when they are loading and show an
  error when a repository cannot be read, instead of staying empty. The
  graph's refresh button spins while it reloads.
- Refresh buttons in file and diff tabs show a tooltip, the Changes view's
  empty state matches the rest of the panel, and the font hints in Settings
  are translated.
- The side panel's tabs are announced as tabs by screen readers.

### Fixed

- Git commands run from AlmaStudio keep the tools on the app's own PATH as
  well as the login shell's, so a Git hook or helper outside the shell's
  PATH is still found.
- Two saves of the same file in quick succession can no longer overwrite each
  other's temporary copy.
- Switching quickly between files, diffs or repositories no longer lets a
  slower, older load overwrite the newer view.
- A terminal whose view stops receiving output no longer grows memory without
  limit.

### Security

- File operations started from a project (open, save, create, rename, move to
  trash) are confined to that project's folder, symlinks included.
- HTML previews can load only the selected file, so a page open in a browser
  tab can no longer probe other files next to it.
- The built-in browser opens only `http` and `https` addresses.
- On Windows, arguments passed to agents through the shell wrapper are quoted,
  and ones that `cmd.exe` would expand are rejected.

## [1.7.0] - 2026-09-22

### Added

- Replace across files from the Search view: a Replace All button, and one
  beside each file, both asking to confirm the number of files and matches
  first, since it writes to every file it touches with no way to undo it
  from within AlmaStudio. Find and replace inside the current file, too
  (⌘F, ⌘H in the code editor), styled to match the rest of the app.

### Changed

- A terminal's scrollbar stays on screen instead of only appearing while
  scrolling, so scrollback depth is visible at a glance.

## [1.6.9] - 2026-09-22

### Added

- Branches in the sidebar's Git panel show as a folder tree when their names
  use `/` as a separator, such as `feature/x`, instead of a flat list — each
  folder collapses on its own. A button sorts them by name or by the branch
  tip's commit date instead.
- Clicking a commit in the sidebar's History graph opens its changed files
  below it, each opening its diff — a click previews it, a double click
  keeps it open — without switching to the full Git Graph tab.

## [1.6.8] - 2026-09-21

### Fixed

- An update found by the automatic check is now offered on the spot. The
  check ran on schedule and found the new version, but only the Updates page
  of Settings ever showed it, so nothing was proposed and the app sat on an
  old version indefinitely. A window now offers it, with its release notes,
  and follows the download through; "Later" keeps quiet about that version.
- The automatic check also runs when the window comes back to the front and
  the interval has passed, since timers do not run while the machine sleeps.
- A background check that fails is written to the app's log instead of
  passing silently for "no update available".
- A terminal restarted after quitting the app opens in the folder you had
  moved to, not the one it was first started in, whenever the shell reports
  its folder to the terminal (OSC 7). The tab's name, when you have not
  chosen one, its tooltip and the folder the Files and Git panels show
  follow it too.

## [1.6.7] - 2026-09-18

### Added

- Open Terminal in the Files panel's right-click menu: a terminal tab
  starts in the file's folder, or in the folder itself when you right-click
  one.

### Changed

- The Git Graph opens diffs as previews too: a click on a file of a commit,
  or of two commits compared, shows its diff in the preview tab, and a
  double click keeps it open.

## [1.6.6] - 2026-09-18

### Changed

- Search results and the Changes list open previews too, as in VS Code: a
  click shows the file or its diff in the one preview tab, which files and
  diffs share, and a double click keeps it open.

## [1.6.5] - 2026-09-18

### Added

- Choose the permissions Codex starts with, in Settings → AI harnesses →
  Codex: Suggest / Ask (approval for every edit and command), Auto (works in
  the project on its own, asks to go beyond it) or Full Auto / YOLO (never
  asks, no sandbox). The default leaves it to Codex's own config, as before;
  a restored tab resumes in the chosen mode.

### Changed

- Files open as in VS Code. A single click in the Files panel opens a file
  as a preview, its tab title in italics, and the next file opened that way
  takes its place instead of piling up another tab. Double-clicking the
  file, or its tab, keeps it open for good, and so does editing it. Rename
  stays in the tab's menu.

## [1.6.4] - 2026-09-18

### Changed

- The Files panel shows hidden files — those whose name starts with a dot,
  such as `.env` — out of the box, including ones listed in `.gitignore`:
  showing hidden files used to leave `.env` out anyway, because nearly every
  project ignores it. The eye button in the panel still hides them, and
  existing installs are switched to showing them once.
- Searching in the Files panel follows the same settings as the tree, so it
  finds hidden files too, and every file when "Respect .gitignore" is off.

## [1.6.3] - 2026-09-16

### Fixed

- The Git panel no longer crashes the window on some repositories. Expand
  All / Collapse All's state was declared after an early return added
  earlier in the same render, so the panel called a different number of
  Hooks once a repository's status arrived than it had before — a mistake
  React usually reports on the spot, but here nothing was catching it (see
  the crash screen fixed below), so it took down the whole window instead.
- A crash anywhere in the interface no longer leaves the whole window blank:
  it now shows a message with a Reload button, and the error is written to a
  log file in the app's data folder so it can be diagnosed after the fact.
- A hidden terminal — of a project other than the one in front, now that
  opened projects stay mounted in the background — no longer keeps its WebGL
  context alive. Every terminal ever opened in a session used to hold one
  regardless of visibility, which could exhaust the platform's budget and
  blank the window; now only the terminal on screen holds one.

## [1.6.2] - 2026-09-16

### Added

- Expand or collapse everything at once, from a button in the Files panel and
  in the Git panel: every folder of the tree, and every section of the Git
  panel. A folder opened after Expand All unfolds with the rest.
- The Git Graph's branch filter has a search box, so picking one branch out
  of a hundred no longer means scrolling the list.

### Changed

- Only the AI harnesses you have installed are offered, the way Visual
  Studio Code and IntelliJ IDEA already are. Claude Code, Codex and OpenCode
  each appear in the + menu, in the File menu — with their shortcut — in the
  empty workspace and in a project's default harness only when their command
  is found, looked up on the PATH your tabs are started with. Settings still
  lists all three, noting the ones not installed, since that is where their
  command is set.

## [1.6.1] - 2026-09-15

### Fixed

- Claude Code and other terminal tabs no longer turn garbled — words
  scattered across the screen, earlier screens drawn over the current one —
  after switching to another project and back, or resizing the window.
  Switching project threw its terminals away and rebuilt them by replaying
  their output at the current width; they now stay as they were. A resize
  reaches the program once the size settles rather than at every step, one
  made while a tab was starting is no longer lost, and a tab in the
  background starts when it is first shown, at its real size.

## [1.6.0] - 2026-09-15

### Added

- Stage, unstage or discard a single hunk from a diff, or just the lines you
  pick in it: click a changed line's numbers, shift-click for a range, then
  use the buttons on the hunk's header. Discarding asks first.
- Merge conflicts are resolved as in VS Code: a file with conflict markers
  shows the current and incoming sides in their own colours, with Accept
  Current Change, Accept Incoming Change and Accept Both Changes above each,
  and Mark as Resolved once none are left. Changes lists conflicted files in
  a group of their own, opening them in the editor.
- Fetch automatically, in Settings → Workspace: every so many minutes for
  the repository in the panel, off unless you set it.

## [1.5.0] - 2026-09-15

### Added

- Git Graph, as in the VS Code extension: a repository's history in a tab of
  its own, opened from the Git panel. Columns for the graph, description,
  date, author and commit; a branch filter; a search that steps through the
  matching commits; and a row for uncommitted changes above HEAD. Clicking a
  commit shows its full message and the files it changed, each opening its
  diff; ⌘-clicking a second commit compares the two.
- Right-click a commit in Git Graph to check it out, create a branch or tag
  on it, merge it or rebase onto it, cherry-pick or revert it, reset the
  current branch to it (soft, mixed or hard, always confirmed first), or
  copy its hash or subject. Branch and tag labels have menus of their own:
  check out, merge, rebase, rename, delete, delete on the remote, push a tag.

## [1.4.0] - 2026-09-15

### Added

- The Git panel does what VS Code's Source Control does. The commit box is
  at the top of Changes too; ⌘Enter commits, and with nothing staged every
  change is committed. Beside Commit are Commit All, Commit (Amend), Commit
  & Push and Commit & Sync, and Sync Changes shows while the branch is
  ahead of or behind its upstream.
- Undo Last Commit, which keeps the changes staged and puts the message
  back in the box.
- Branches: create, rename, delete (asking again before losing unmerged
  commits), merge into the current one, rebase onto; remote branches checked
  out as a local branch tracking them, or deleted on the remote. A merge or
  rebase that stops on conflicts gets a banner to continue or abort it.
- Stashes, with untracked files if wanted, to apply, pop or drop; tags to
  create, delete and push; Pull (Rebase).
- Discard All Changes and Delete All Untracked Files in Changes.

### Changed

- Commits and every other change to a repository run through your own
  `git`, so commit hooks run and commits are signed when you sign them.
  `git` runs with your login shell's PATH, which hooks and credential
  helpers such as `gh` need.

## [1.3.0] - 2026-09-15

### Added

- Fetch, pull and push buttons in the Git panel, as in VS Code. They run
  your own `git`, so its credentials, SSH keys and settings apply, and a
  branch pushed for the first time is published with an upstream.
- A commit graph in the Git panel in place of the plain history: every
  local and remote branch in a coloured lane of its own, merges drawn where
  they join, and branch and tag labels on their commits.

## [1.2.1] - 2026-09-14

### Added

- IntelliJ IDEA in the + menu, next to Visual Studio Code, to open the
  project folder in. Both are listed only when installed, in a group of
  their own below Open Folder as Tab.

### Changed

- Visual Studio Code opens in its own window instead of a tab: shown inside
  AlmaStudio it did not work well enough. VS Code tabs left from 1.2.0 are
  closed.

## [1.2.0] - 2026-09-14

### Added

- Search across a folder's files from the right panel, as in VS Code: match
  case, whole words and regular expressions, files to include and exclude,
  and results grouped by file. Clicking a result opens the file at that line.
  Find in Files (⇧⌘F) goes straight to it.
- Visual Studio Code from the + menu. With VS Code's command-line tools
  installed it opens inside AlmaStudio as a tab, served on this machine only
  and behind a token; otherwise VS Code opens in its own window.

## [1.1.1] - 2026-09-11

### Fixed

- The interface fits its window again. After the window had once been wider
  than the screen, the app could open with everything laid out wider than
  the window — the title off-centre, the right panel and its buttons cut off
  — and resizing did not help. The page is now sized to the window as it
  actually is, every time it changes, and a saved size too big for the
  screen is trimmed once the window is shown.

## [1.1.0] - 2026-09-11

### Added

- Projects can be grouped by category. Give a project a category in its
  settings and the sidebar lists it under that heading, in a section that
  folds away with a click; projects without one stay at the top. Dragging a
  project among another category's projects moves it there.
- Repositories found beneath a project folder can be pinned in the Changes
  and Git panels, and pinned ones are listed first.

### Fixed

- "No tabs open", shown by a project with no tabs, is centred in the window
  again instead of sitting against the left edge.

## [1.0.9] - 2026-09-11

### Fixed

- Scripts and tools run in AlmaStudio's terminals can use Calendar and
  Reminders again. macOS asks the app hosting a terminal for that access, and
  AlmaStudio did not declare it, so the request was refused without a prompt
  and AlmaStudio never appeared under Calendars or Reminders in System
  Settings. It now asks the first time, the way iTerm does.
- A Claude Code tab no longer starts with its text out of place, with
  `^[[I^[[?1;2c` near the top, until the window was resized. Replaying the
  tab's previous output made the terminal answer the questions Claude Code
  had asked of it last time, and the answers reached the new session as it
  started, shifting everything it drew after them.

## [1.0.8] - 2026-09-10

### Fixed

- The app no longer freezes after the Mac wakes from sleep. Saving the
  window's position from a background thread could deadlock against the
  window moving at the same moment, which is exactly what happens while the
  displays are reconfigured on wake; the window stopped responding for good
  and had to be force-quit.

## [1.0.7] - 2026-09-10

### Added

- A project's icon can be one of the app's own icons instead of an emoji,
  drawn in the project's colour.

### Fixed

- Links clicked in a terminal open in the default browser. The app could
  call "open URL" but had been given no URL it was allowed to open, so every
  link — in terminals, Markdown previews and Help → Documentation — was
  refused without a word. Links a program marks up itself (OSC 8) open too.
- Claude Code tabs resume their own conversation after a restart. They all
  continued the folder's most recent one, so three tabs on three sessions
  came back on the same. Each tab now records which session it is on,
  following /clear and /resume as well; tabs from before this version
  continue the latest conversation one last time.

## [1.0.6] - 2026-09-10

### Added

- Images (PNG, JPEG, GIF, WebP, AVIF, BMP, ICO) and PDFs open in a viewer
  instead of "binary file". Images sit on a checkerboard and switch between
  fit and actual size with a click.
- HTML and SVG files get a Preview beside their source, like Markdown. SVG
  previews follow unsaved edits; HTML pages render from the saved file with
  their stylesheets and images, and with scripts switched off.

### Changed

- Splits belong to a tab. Split Right and Split Down divide only the tab in
  front, and every other tab stays full screen. Each pane runs one session
  under a small header of its own, and a new pane starts the same kind of
  session in the same folder. Drag a tab onto a pane's edge to put it beside
  it, or use Move to New Tab to take a pane out again.
- ⌘W closes the focused pane (the tab, when it is not split); ⇧⌘W closes the
  whole tab.
- Existing layouts open with every session as a tab of its own.

## [1.0.5] - 2026-09-10

### Fixed

- Option key combinations type their character in terminals, whatever the
  keyboard layout: on an Italian keyboard Option+5 gives ~, and @ # [ ] { }
  work too. Option as a Meta key is now a choice in Settings → Terminal,
  off by default.
- On Windows, characters typed with AltGr in the file editor are typed
  rather than run as shortcuts: on an Italian keyboard [ and ] folded and
  unfolded the whole file, and on a German one \ re-indented it.

## [1.0.4] - 2026-09-10

### Fixed

- Shift+Enter in an agent tab starts a new line instead of sending the
  message.
- ⌘+ zooms in. Zoom In never had a working keyboard shortcut; ⌘= works too.
- Check for Updates… opens Settings on the Updates page, where the result of
  the check appears, instead of on Appearance.

## [1.0.3] - 2026-09-10

### Added

- OpenCode tabs, alongside Claude Code and Codex: from File → New OpenCode
  Tab (⇧⌘O), the + menu, or as a project's default tab type. Restarting a
  tab continues its last session.
- Dropping files from Finder or Explorer onto a terminal or agent tab types
  their paths into it, quoted for the shell, as a native terminal does.

### Changed

- Tabs and projects are dragged with the pointer rather than the browser's
  drag and drop, with a label that follows the pointer. Esc cancels a drag.

### Fixed

- Dropping a file anywhere in the window no longer replaces the app with the
  file's contents.
- With a Retina screen and a standard external monitor, the window could open
  with the whole interface squeezed into its top-left corner until it was
  resized.

## [1.0.2] - 2026-09-10

### Fixed

- Apple silicon Macs were offered the Intel update package, which failed
  verification: both builds were published under the same file name.
- Windows and Linux were missing from the update feed.

## [1.0.1] - 2026-09-10

### Added

- Quitting asks for confirmation.
- Repositories inside a project folder that is not itself a repository are
  found and listed as an accordion.

### Fixed

- The macOS app would not open ("AlmaStudio is damaged"): it is now signed
  with Developer ID and notarised by Apple.
- The window's position and size are remembered properly.

## [1.0.0] - 2026-09-10

First release.

### Added

- Projects in a reorderable sidebar, each with its own colour and icon.
- Claude Code, Codex and shell tabs in a tiling layout; tabs can be dragged
  between panes or onto a pane's edge to split it.
- A side panel with git status, staging, commits and diffs, and a file tree
  with create, rename and delete.
- Files open in tabs with syntax highlighting, editing and Markdown preview.
- Browser tabs.
- Terminal find, restart and stop, and an activity indicator showing when an
  agent is working or waiting.
- Themes, including VS Code, One and Dracula, in light and dark.
- English and Italian.
- Over-the-air updates.

[Unreleased]: https://github.com/Irregulab/almastudio/compare/v1.7.0...HEAD
[1.7.0]: https://github.com/Irregulab/almastudio/compare/v1.6.9...v1.7.0
[1.6.9]: https://github.com/Irregulab/almastudio/compare/v1.6.8...v1.6.9
[1.6.8]: https://github.com/Irregulab/almastudio/compare/v1.6.7...v1.6.8
[1.6.7]: https://github.com/Irregulab/almastudio/compare/v1.6.6...v1.6.7
[1.6.6]: https://github.com/Irregulab/almastudio/compare/v1.6.5...v1.6.6
[1.6.5]: https://github.com/Irregulab/almastudio/compare/v1.6.4...v1.6.5
[1.6.4]: https://github.com/Irregulab/almastudio/compare/v1.6.3...v1.6.4
[1.6.3]: https://github.com/Irregulab/almastudio/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/Irregulab/almastudio/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/Irregulab/almastudio/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/Irregulab/almastudio/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/Irregulab/almastudio/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/Irregulab/almastudio/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/Irregulab/almastudio/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/Irregulab/almastudio/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/Irregulab/almastudio/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/Irregulab/almastudio/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/Irregulab/almastudio/compare/v1.0.9...v1.1.0
[1.0.9]: https://github.com/Irregulab/almastudio/compare/v1.0.8...v1.0.9
[1.0.8]: https://github.com/Irregulab/almastudio/compare/v1.0.7...v1.0.8
[1.0.7]: https://github.com/Irregulab/almastudio/compare/v1.0.6...v1.0.7
[1.0.6]: https://github.com/Irregulab/almastudio/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/Irregulab/almastudio/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/Irregulab/almastudio/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/Irregulab/almastudio/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/Irregulab/almastudio/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/Irregulab/almastudio/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/Irregulab/almastudio/releases/tag/v1.0.0
