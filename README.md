# The IDE: builds

The IDE is a desktop IDE for working with coding agents: run agent sessions next to your projects, read what they
changed, send them notes, and keep the code, Git and history in one window.

This repository holds the installers for the private preview. Download them from [Releases](../../releases): the
newest release is at the top.

| File | For |
|---|---|
| `The-IDE-<version>-arm64.dmg` | macOS 13 or later on Apple Silicon |
| `the-ide_<version>_amd64.deb` | Linux x86_64: Debian 12+, Ubuntu 22.10+ and relatives (experimental) |
| `the-ide_<version>_arm64.deb` | Linux ARM: Debian 12+, Ubuntu 22.10+ and relatives (experimental) |

## Install

### macOS

1. Open the `.dmg` and drag **The IDE** onto **Applications**.
2. Start The IDE from Applications. The app is not notarized by Apple yet, so the first start is refused with
   *"The IDE" Not Opened: Apple could not verify...*. Let it through once, either way:
   - **Terminal:** run
     ```
     xattr -dr com.apple.quarantine "/Applications/The IDE.app"
     ```
     then start The IDE as usual.
   - **System Settings:** click **Done** in the dialog, open **System Settings > Privacy & Security**, scroll to
     **Security**, click **Open Anyway** next to *"The IDE" was blocked*, and confirm with your password.

   (Right-click > Open no longer gets past this on macOS 15 and later.)
3. After that it starts like any other app. Each new version needs step 2 once again.

**Update:** quit The IDE, then install the new `.dmg` the same way, replacing the old app.
**Uninstall:** move The IDE from Applications to the Bin (your data stays, see [Your data](#your-data)).

### Linux (experimental)

```
sudo apt install ./the-ide_<version>_amd64.deb     # or _arm64.deb on ARM
```

Use `apt install` with the `./` path, not `dpkg -i`: apt installs the libraries the package needs. Then start
**The IDE** from the applications menu, or run `the-ide`.

**Update:** install the new `.deb` the same way. **Uninstall:** `sudo apt remove the-ide`.

## Getting started

1. **Add your projects.** The first start opens an empty workspace: click **Add Folder to Workspace...** and pick a
   project folder. Add as many as you like; a workspace is a named list of projects, and the workspace name in the
   title bar opens the menu to create, rename and switch workspaces. A folder that holds several Git repositories can
   add them as separate projects.
2. **Install an agent.** Open Agent Sessions (⌘2), then **New Session ⌄ > Manage Agents...**. Install an agent from
   the list (Claude Agent, Codex, Gemini CLI, GitHub Copilot, Junie, OpenCode and many more from the ACP
   registry). Agents that run through `npx` or `uvx`
   need Node.js or uv installed. Sign in the way the agent asks on its first run.
3. **Start a session.** Click **New Session** in Agent Sessions and write a prompt. Before the first
   prompt you can switch the agent and choose to run it in a new Git worktree instead of the project itself.
4. **Review what it did.** Each turn ends with a "files changed" card: open a file for the turn's diff, or open the
   Review tab for the whole change. Leave notes on lines; they wait in the session's prompt box and go out with your
   next message.

## What's in it

- **Workspaces:** several projects in one window, with a Workspace tree showing Git status, multi-selection, speed
  search, drag and drop, rename / move / copy / delete with undo, and Compare Directories.
- **Agent sessions** over the Agent Client Protocol: streamed replies, tool calls with their command output, plans,
  permission prompts; stop a turn, switch model, effort and mode; rename, pin, group and search sessions; run a
  session in its own Git worktree; send files or a selection to a new session (Add to Agent Context).
- **Coordinator bots and items:** a workspace-level agent that starts and steers worker sessions; items track that
  work and each opens as a story of what happened and what it needs from you.
- **Review:** the Review tab turns a change (an agent turn, local changes, a worktree, a branch, chosen commits) into
  one document of steps, with Mark Reviewed and "Since your review"; review notes go back to the session that wrote
  the lines.
- **Editor:** syntax highlighting, change markers, sticky lines, breadcrumbs, Markdown preview, find and replace,
  Find in Files, split editors, undo that survives closing the tab.
- **Navigation:** Search Everywhere (Double ⇧), Recent Files, Recent Locations, Back / Forward.
- **Git:** commit across all repositories and worktrees, a log with one graph for every repository, branches, push,
  update, three-way merge.
- **Local History:** every change to project files is recorded, whoever made it, so you can revert anything,
  including one agent turn or a whole session, without losing your own edits.
- **Terminal** (⌥F12).

## Keyboard shortcuts

| Keys | Action |
|---|---|
| ⌘1 / ⌘2 / ⌘0 / ⌘9 | Workspace / Agent Sessions / Commit / Git log |
| ⌥F12 | Terminal |
| Double ⇧, ⇧⌘O, ⇧⌘A | Search Everywhere, Go to File, Find Action |
| ⌘E, ⇧⌘E | Recent Files, Recent Locations |
| ⌥⌘← / ⌥⌘→ | Back / Forward |
| ⌘F, ⌘R, ⇧⌘F | Find, Replace, Find in Files |
| ⌘K, ⇧⌘K, ⌘T | Commit, Push, Update |
| ⌥⇧C | Recent Changes (Local History) |
| ⌘W, ⌘Q | Close tab, Quit |

On Linux, ⌘ is the Super key.

## Starting from a terminal

```
"/Applications/The IDE.app/Contents/MacOS/the-ide" ~/projects/app   # macOS
the-ide ~/projects/app                                               # Linux
```

With no argument The IDE opens your most recent workspace. With a folder it opens the workspace that holds that folder,
or a new workspace with it. With a `.ijws` file (**Save Workspace As...** in the workspace menu writes one) it opens that
workspace, which is handy for sharing a set of projects with a team.

## Your data

Workspaces, settings, Local History, agent sessions, review notes and installed agents are kept in:

- macOS: `~/Library/Application Support/The IDE`
- Linux: `~/.local/share/The IDE`

Nothing is written into your projects, except Git worktrees you ask for (kept in that folder too) and items, which
are files in a project's `.beans/` folder. Delete the folder to start from scratch.

## Known limitations

- macOS: Apple Silicon only, and not notarized yet (see Install).
- Linux: experimental. Not yet tried on a real desktop; no menu bar; shortcuts use Super; needs a Vulkan driver
  (`mesa-vulkan-drivers` covers Intel, AMD and most others).
- Running a project (Run / Debug configurations) and code intelligence (completion, go to declaration) are not there
  yet.

## Reporting problems

Tell us what you did, what you expected and what happened, with a screenshot where it helps. Say which version you
run: the release name, or **The IDE > About The IDE** on macOS.

For a problem with starting or drawing, run The IDE from a terminal with its log on and attach the output:

```
TIDE_LOG=info "/Applications/The IDE.app/Contents/MacOS/the-ide"     # macOS
TIDE_LOG=info the-ide                                                 # Linux
```
