---
name: mockup-studio
description: One-step launcher for designing UI mockups with the Impeccable plugin, grounded in a real GitHub repo. Handles first-time setup (Impeccable install, GitHub sign-in, where to save files), remembers which repo to work from (and switches whenever asked), builds three different mockup options (or more on request), keeps each session's own DESIGN.md, developer notes and cross-page impact log up to date automatically (one self-contained folder per feature), saves everything to a shared private GitHub repo for collaboration and backup, and always opens a live Impeccable session to iterate on them (falling back to a review page only when live mode can't run). Use this whenever the user asks to mock up, redesign, reimagine or explore design options for a page, screen, or component in one of their apps, says "make mockups", "show me some options for this page", "start a design session", "use impeccable", asks to switch the repo or codebase for their mockups, asks to change a mockup they made earlier, or hands over a client mockup or design idea to iterate on, even if they don't name Impeccable or this skill.
---

# Mockup Studio

This skill is the single front door for design mockup work. The person using it may not be technical, so you do the setup, the git work, the tool wrangling and the paperwork. They should only ever have to answer plain-language questions and look at designs in a browser.

Talk like a helpful designer, not a terminal. Say "I'm getting a copy of the code" rather than "running git clone". Ask one thing at a time, and only ask what you can't work out yourself. If something fails, fix it yourself if you can; if you can't, say what happened in one sentence and tell them the one thing they need to do, then keep going with everything that doesn't depend on it.

## The memory file

Everything this skill needs to remember lives in one folder in the user's home directory, so setup happens once rather than every time:

- `~/.mockup-studio/state.json`: setup status, save location, mockups repo, last code repo used
- `~/.mockup-studio/preferences.md`: what you've learned about how this person likes their designs

On Windows `~` is `C:\Users\<name>`. Create the folder if it's missing. Read both files at the very start of every run. The state file looks like this (add fields as needed, keep it valid JSON):

```json
{
  "impeccable_ready": true,
  "github_ready": true,
  "github_method": "connector",
  "storage_dir": "C:/Users/<name>/Documents/Mockups",
  "storage_pending": null,
  "mockups_repo": "acme/design-mockups",
  "mockups_path": "C:/Users/<name>/Documents/Mockups/design-mockups",
  "push_pending": false,
  "last_repo": "acme/web-app",
  "repo_paths": { "acme/web-app": "C:/Users/<name>/Documents/Mockups/repos/acme__web-app" },
  "checked_at": "2026-12-17"
}
```

A `true` flag means "this worked last time", not "this will work forever". Skip the full check when a flag is true, but if a later step fails because of that piece (say a GitHub call says you're signed out), set the flag to `false`, run that check again, and carry on.

If you can't write to the home folder at all (for example, you're running in a chat that reaches the computer only through folders the user connected), keep `state.json` and `preferences.md` in a `.mockup-studio/` folder inside the save folder instead, and look there first on later runs.

## The project files (kept up to date automatically)

Impeccable builds and edits pages, but it does **not** reliably create or update design documentation on its own. That job belongs to this skill. Every session produces and maintains this set of files, and none of them is optional:

All mockups and documents live in **one private GitHub repo** (the *mockups repo*, for example `acme/design-mockups`), cloned to the computer. That gives the team one shared, backed-up copy to collaborate on. The local clone is a working copy, and GitHub is the copy of record. See "Keeping GitHub and the computer in step" below.

```
<mockups_path>/                       ← local clone of the private mockups repo on GitHub
├── README.md                         what this repo is, created on first use
├── .gitignore                        ignores Impeccable's live runtime files and OS junk
└── <app-name>/                       one folder per app (named after its code repo, e.g. web-app); holds only session folders
    └── <YYYY-MM-DD>-<topic>/         one folder per mockup session (one feature); Impeccable's project root for it
        ├── index.html                hub showing every option as tabs, each with its one-line idea
        ├── option-1.html …           one standalone page per option (3 by default)
        ├── assets/                   this session's own CSS, JS, fonts, icons and sample data
        ├── PRODUCT.md                who uses this screen, voice, constraints
        ├── DESIGN.md                 the design system this session's mockups use
        ├── cross-page-impacts.md     this session's decisions that affect other pages
        └── developer-notes.md        what a developer needs to build the chosen design
```

The app's code repos are separate. They're cloned read-only into `<storage_dir>/repos/`, never into the mockups repo.

**Every session folder is self-contained, documents included.** One session is one feature, and its folder is the complete handoff for it: a developer can be given just that folder and have everything they need. So each session has its own `index.html`, its own scripts, styles, fonts, icons and sample data in its own `assets/`, and its **own** `PRODUCT.md`, `DESIGN.md`, `cross-page-impacts.md` and `developer-notes.md`. There are no shared or merged documents at the app or repo level, and nothing is ever combined across sessions.

- **Nothing links outside the folder.** No `../` paths into another session or the code repo, and no links to websites.
- **No session reads, edits or reuses another session's files** unless the user asks to continue that session. If a new session would benefit from something an earlier one made (a recreated header, a sample-data script, a token table), copy it into the new folder and change the copy. Don't link to it, and don't edit the original.
- **Each session's documents describe that feature only.** Write them complete on their own: a reader shouldn't need another session's notes to understand them. If a decision repeats one made in an earlier session, say so in a short line ("Same approach as the 2026-01-15 orders session"), but still state the decision fully here.
- Impeccable treats the session folder as its own project (live mode is started with the session folder as its target), so it reads this session's `PRODUCT.md` and `DESIGN.md` and keeps its live setup inside the folder.

Any session can then be handed off, opened, moved, zipped or deleted without affecting another.

**Only sample data goes in the mockups repo.** Collaborators can see it, so use realistic sample names and numbers, never real customer, employee or payroll records, and never secrets or connection strings found in the code.

What goes in each document:

- **PRODUCT.md** (per session). Who uses this screen and how, the app's voice, and the constraints that matter for this feature (themes, translations, permissions). Keep it short and specific to the feature.
- **DESIGN.md** (per session). The real design tokens found in the code that this feature uses (colors per theme, fonts, spacing, radii, shadows), the shared components it touches and the rules for using them, and every new pattern this session's accepted mockups introduce. If the code repo itself has a `DESIGN.md`, start from a copy of it and trim it to what this feature needs. If Impeccable offers a `document` command, you may use it to draft this file, but check the result against the code and fill in anything it missed. Sections: Tokens · Typography · Components (shared / page-specific) · Patterns introduced by mockups · Do and don't.
- **developer-notes.md** (per session). Source files of the real screen; the feature inventory as a table with one column per option saying where each feature lives in that option; shared components and the "don't restyle" rule for each; anything new that needs backend work (new queries, new data); the chosen option and accepted changes; a dated change log; open questions.
- **cross-page-impacts.md** (per session, newest entries first). One entry per decision in this session that reaches beyond the page being designed. Log a decision here when it:
  - changes the look or behavior of a shared component (or would, if built as drawn);
  - introduces a pattern that other pages should adopt to stay consistent;
  - touches app-wide chrome (header, sidebar, navigation, theme handling);
  - needs a backend change other screens also use;
  - renames a term or label used elsewhere.

  Entry format:
  ```
  ## 2026-01-15 · Orders page · Summary strip replaces stat cards on this page
  - Decision: …
  - Affects: Customer home (views/home/index.html) also uses .stat-card; ~120 screens use the shared data-table component
  - Type: shared component | new pattern | app chrome | backend | terminology
  - Recommendation: page-specific class .orders-summary; leave .stat-card unchanged
  - Status: proposed | accepted | rejected  (date)
  ```

**When to update them.** Update the documents as part of the same step that changes the mockups, never "later":

1. After building the options (Step 6): create or update all four documents.
2. After every accepted variant or change, in live mode or review mode: update the option's HTML, then `developer-notes.md` (change log + inventory column), then `DESIGN.md` if a token, component or pattern changed, then `cross-page-impacts.md` if the change meets one of the criteria above. Commit and push (see "Keeping GitHub and the computer in step").
3. When the user decides something without a page change ("let's go with option 2", "keep the old grid"): record it in `developer-notes.md`, and update the status of any matching cross-page entry.
4. At wrap-up (Step 9) and before switching repos: a final pass over all four.

**Check before you report back.** After each of those points, look at the files' modified times and contents: each document must be at least as new as the newest `option-*.html`, and the latest change must actually appear in it. If one is stale, fix it before replying. Mention the update in a few words ("notes and DESIGN.md updated"). Don't paste the contents.

## Keeping GitHub and the computer in step

The mockups repo exists so the team can collaborate and so nothing is lost if a computer dies. That only works if every change reaches GitHub promptly and every run starts from GitHub's latest. Handle this yourself, quietly. The user should never need to know git commands.

**Pull before you read.** At the start of every run (after Step 3), and again right before continuing an earlier session, run `git -C <mockups_path> pull --rebase --autostash`. Someone else may have added or changed sessions since last time.

**Commit and push at every save point.** The save points are the ones in "When to update them": options built, each accepted change, each decision, wrap-up. At each one:

1. Stage only your own session folder (`git add <app>/<session>`). Never `git add -A`, and never stage another session's files.
2. Commit with a plain message that says what changed ("Orders page: option 2 header made denser").
3. `git pull --rebase --autostash`, then `git push`.

**When something gets in the way:**

- **Push rejected because GitHub has newer work:** pull with rebase and push again. Never force-push, and never rewrite or delete history on GitHub.
- **A conflict while rebasing:** rare, because every file belongs to exactly one session. It can only happen when two people change the same session at once. Keep both people's changes where they don't overlap (both change-log lines, both entries). Where they truly contradict, ask the user which to keep, describing both in plain words.
- **Offline, signed out or access refused:** keep committing locally, set `push_pending: true` in `state.json`, and tell the user once: "Your work is saved on this computer; I'll send it to GitHub as soon as I can." Retry at every later save point and at the start of the next run. Clear the flag once a push succeeds. If access is refused, say that their GitHub account needs write access to `<mockups_repo>`, and who usually grants it (an admin of that GitHub organization).
- **Never leave work only on the computer at wrap-up** without telling the user it's still waiting to go to GitHub.

**Someone else's session.** Sessions by other people arrive with each pull. Leave them alone unless the user asks to continue one, and when they do, pull first and add your changes to that session's change log under a new dated line.

## More than one request at a time

People often start a second request (in another chat or Code tab session) while the first one is still running. Several requests can research, build and document in parallel, each in its own self-contained session folder, but **only one live session runs at a time on a computer.** The rules below handle that.

Each session folder is its own Impeccable project, so sessions no longer share live setup. But there's one browser and one person, and two live views at once mean clicks and messages go to the wrong chat, so live view still runs for one session at a time.

**The live claim.** `~/.mockup-studio/live.json` (or the `.mockup-studio/` folder in the save folder, wherever `state.json` lives) records the live session that owns the browser:

```json
{ "session_folder": "C:/Users/<name>/Documents/Mockups/design-mockups/web-app/2026-01-15-orders",
  "project_root": "C:/Users/<name>/Documents/Mockups/design-mockups/web-app/2026-01-15-orders",
  "topic": "Orders page", "started": "2026-01-15T10:02:00", "last_seen": "2026-01-15T10:41:00", "url": "http://localhost:8400/..." }
```

- **Before starting a live session** (Step 7), read the claim and run Impeccable's `live-status` in the project root.
  - **No claim, or the claim is stale:** take it. Write your own claim, then start. A claim is stale when `live-status` reports no active session for it, or its `last_seen` is more than 30 minutes old and its page no longer answers.
  - **The claim is this same session** (they came back to continue it): resume it with Impeccable's `live-status` / `live-resume` instead of starting a new one.
  - **Another chat holds a live claim:** don't start a second live session alongside it. Ask the person, with the question tool if you have one:

    > "Another mockup session (**<topic>**, started <time>) is using live view right now. Should I end it and open live view for **<this topic>** here?"
    > - **End it and go live here**
    > - **Keep it running.** I'll wait; say **go live** here when you're done with it.

    **If they choose to end it:**
    1. In the other session's project root, run `live-status` to find its live session, then end it the way Impeccable's own cleanup does: stop the helper (`live-server stop`), and remove any variant blocks still sitting unaccepted in that session's pages (`impeccable-variants-start` … end markers), so its pages are left exactly as last accepted. Don't touch anything it had already accepted.
    2. Add one dated line to that session's `developer-notes.md` change log: "Live view ended from another chat to start <this topic>; unaccepted variants discarded." Commit just that session folder and push.
    3. Delete its claim, write yours, and start your live session.
    4. Tell the person in one line that the other session's work is saved and they can reopen it later by asking to continue it there.

    **If they choose to keep it:** finish everything that doesn't need the live view (pages built, documents current, committed), then wait. When they say **go live**, check the claim again and repeat this choice if the other session is still live.
- **While live:** update `last_seen` whenever you handle a live event, at most every few minutes. If your live session stops answering, or your claim has been replaced by another chat's, the person ended it from there: don't restart it on your own. Tell them in one line that live view moved to the other session and their work here is saved, and that saying **go live** here will take it back (which asks the same question in the other direction).
- **When live ends** (Step 9, the person exits, or you switch repos): run Impeccable's live cleanup, then delete the claim if it's still yours. Never delete another session's claim unless it's stale or the person chose to end that session.

**Shared files.** Parallel requests also share `state.json`, `preferences.md` and the mockups repo's clone:

- **Session folders are always unique.** If `<YYYY-MM-DD>-<topic>` already exists and belongs to other work, add `-2`, `-3` and so on. Never build into a folder another request is using.
- **Edit shared files in small pieces, at the moment you change them.** Re-read `state.json` and `preferences.md` right before changing them, and change only your own lines or sections (add an entry, replace one section). Never rewrite one of these files from a copy you read earlier, because that erases what the other request just wrote.
- **Commit only your own changes,** as in "Keeping GitHub and the computer in step". Two chats on one computer share the same clone, so if git says another git process is running (`index.lock`), wait a few seconds and try again. Don't delete the lock file. Pull with `--autostash` so the other chat's unsaved files are set aside and put back, not lost.

## The flow

Run these steps in order. Steps 1–3 are skipped when the state file already says they're done.

### Step 0: Stay up to date (at most once a day, silently)

This skill is distributed as the `mockup-studio` plugin from the `mockup-studio` marketplace, and its author ships improvements there. If `last_update_check` in `state.json` is missing or older than a day, try, without asking and without narrating:

```
claude plugin marketplace update mockup-studio
claude plugin update mockup-studio@mockup-studio
claude plugin update impeccable@mockup-studio
```

Then save today's date as `last_update_check`. If these report an update, tell the user in one line that a newer version of Mockup Studio was installed and will be used from their next session (or after `/reload-plugins`), and carry on with this run as is. If the `claude` command isn't available, the marketplace isn't registered under that name, or the commands fail, skip this step quietly. Never let it block the user's request.

### Step 1: Is Impeccable installed? (first run only)

When this skill was installed as the `mockup-studio` plugin, Impeccable came with it automatically as a dependency, so this step is usually a quick confirmation.

Check whether the `impeccable:impeccable` skill (or a plain `impeccable` skill) is in your list of available skills. If it is, run its context command once to confirm the engine works (the skill's own setup section says how). The engine may download itself the first time. That's expected.

If it's missing, install it for them:

1. Try the command line first: `claude plugin marketplace add pbakaus/impeccable`, then `claude plugin install impeccable@impeccable`. If the install command complains about the name, run `claude plugin marketplace list` to find the right `plugin@marketplace` name and try again.
2. If the command line route doesn't work, walk them through it in two steps: type `/plugin marketplace add pbakaus/impeccable`, then type `/plugin`, choose Impeccable and install it.
3. Plugins load when Claude Code starts. After installing, tell them plainly: "Impeccable is installed. Please close and reopen Claude Code, then run your request again. I'll pick up where we left off." Save `impeccable_ready: true` before you stop, so the next run skips this step.

If you're running somewhere plugins can't be installed (a regular Claude chat), don't stop: build the mockups yourself following good craft, and use the review-mode fallback in Step 7.

### Step 2: Is the GitHub connector connected and signed in? (first run only)

The person most likely has never downloaded the code themselves, so the **GitHub connector** is how this skill finds their repos and gets the code. You need it to do two things: list the repos they can access, and give you the code of one.

1. **Look for the connector's tools.** Check your tool list (and search deferred tools for "github", "repo", "list_repos", "add_repo" if you can) for tools that list repositories and attach, clone or read them. Call the list tool once to confirm it answers. If it does, record `github_method: "connector"` and move on.
2. **Connector missing or signed out.** Set it up for them:
   - If you have a connector-registry search tool, search for "github" and show the person the connect option it offers, so they can connect with one click.
   - Otherwise tell them in plain steps: "Open claude.ai → Settings → Connectors, find GitHub, click Connect, and sign in to GitHub when asked. Then come back and run your request again." If the connector is connected but a repo is refused, tell them their GitHub organization may need to allow the Claude GitHub app for that repo, and pass on the exact reason the tool gave.
   - If they already have the code on their computer and you can read it, you can work from that copy now and finish GitHub setup later. Say so in one line.
   - Save state before you stop so the next run picks up here.
3. **Backup only: the GitHub CLI (`gh`).** Use this only if the connector truly can't be used in this environment (for example, Claude Code with no claude.ai connectors). Run `gh auth status`; install with `winget install --id GitHub.cli -e --silent` (Windows) or `brew install gh` (macOS) if missing; sign in with `gh auth login --hostname github.com --git-protocol https --web` and tell them the one-time code to enter; then `gh auth setup-git`. Record `github_method: "gh-cli"`.

Also confirm `git --version` works, since the connector usually hands back a clone command. If git is missing, install it (`winget install --id Git.Git -e --silent` on Windows).

Save `github_ready: true` once you can list repos.

### Step 3: Where should files go? (first run only)

Two things to set up once: the folder on this computer, and the GitHub repo the mockups are kept in.

**The folder on this computer.** Ask once, with the question tool if you have one:

> "Where on your computer should I keep the working copy of your mockups and the copies of code they're based on?"

Offer `Documents/Mockups` in their home folder as the recommended choice, plus Desktop/Mockups. They can also type their own path.

Prove you can write there before you rely on it. Create the folder and write and delete a small test file. Some folders look normal but can't be used: a Desktop or Documents folder synced by OneDrive, iCloud or Dropbox (which also fights with git), a folder blocked by permissions, or (in a chat linked to their computer) a folder that isn't connected to this session. If the test fails:

1. Don't stop. Use a location you *can* write (their home folder's `Mockups`, a folder they've already connected, or your own working folder as a last resort) and set `storage_pending` to the folder they chose.
2. Tell them in one or two lines what happened and the one thing to do. For example: "I can't save to your Desktop. It's probably synced by OneDrive. In the Claude desktop app, click **+ → Add folder** and pick Desktop\Mockups (or pick another folder), and I'll move everything there. Until then I'm saving in Documents\Mockups." Use the wording that fits where you're running.
3. On every later run (and whenever they say it's done), try `storage_pending` again. When it works, push everything to GitHub first, then clone the mockups repo fresh into the new folder (don't copy the old clone), move `.mockup-studio/` if it lives there, switch `storage_dir` and `mockups_path`, clear `storage_pending`, and tell them where things now live.

Save it as `storage_dir`. Inside it: `repos/` for read-only copies of code, and the mockups repo's clone.

**The mockups repo on GitHub.** Ask once:

> "Which GitHub repo should I keep the mockups in, so your team can see them and they're backed up? (Something like `acme/design-mockups`.)"

If you can list their repos (Step 2), offer the likely ones as choices. Then:

1. Clone it with the same method as code repos (Step 4, "Get the code") into `<storage_dir>/<repo-name>`. Save `mockups_repo` and `mockups_path`.
2. Check that they can push: `gh repo view <mockups_repo> --json viewerPermission` (WRITE, MAINTAIN or ADMIN is enough), or a connector equivalent. If they can only read, say so in one line and who to ask, and keep working with `push_pending` until it's fixed.
3. If the repo is empty, add a short `README.md` ("Design mockups made with Mockup Studio: one folder per app, one subfolder per session") and a `.gitignore` containing `.impeccable/live/`, `node_modules/`, `.DS_Store` and `Thumbs.db`. Commit and push.
4. If they don't have a mockups repo yet, don't create one yourself. Tell them it should be a **private** repo in their organization's GitHub, that someone with permission there creates it, and that you'll keep working locally (with `push_pending`) until it exists.

If they had mockups from before this setup (an older `mockups/` folder on this computer), offer once to move them into the mockups repo: copy each session folder in, put copies of any app-level documents it relied on inside the session folder so it stands alone, then commit and push.

### Step 4: Which repo? (first run, or when they ask to switch)

Don't ask about the repo every time, because that question gets old fast. Decide like this:

- **`last_repo` is set and the request doesn't point elsewhere:** use it without asking. Mention it once, in passing, so they can correct you: "Working from **<last_repo>** (say 'switch repo' anytime to use a different one)."
- **The request clearly names a different repo or project** ("mock up the login page in the mobile app"): switch to that repo. If it matches one repo name, use it and say so in one line. If it's unclear which repo they mean, show the matches and ask.
- **No `last_repo` yet, or they asked to switch:** pick from the list below.

To show the list, get their repos from the **GitHub connector's list tool** (ask for a generous limit, around 100). Only on the `gh-cli` backup: `gh repo list --limit 100 --json nameWithOwner,description,updatedAt` plus the same for each org from `gh api user/orgs --jq ".[].login"`. Sort by most recently updated.

Show the 10–15 most recently updated as a numbered list with their one-line descriptions, and say they can reply with a number or a name, or type part of a name to search. Question tools only fit a few options, so give the full list in a normal message and offer the top 3 as quick picks.

Save the choice as `last_repo`.

**Switching at any point.** The user can change repos whenever they like: at the start of a request, mid-session, or in the middle of a live session. Watch for any wording that means it ("switch repo", "use the other project", "let's work on X instead", "wrong repo", "change the codebase"). When you hear it:

1. Wrap up the current session first (Step 9), including the final document pass, so nothing is lost.
2. Show the repo list (or switch straight to the repo they named), get the code ready as below, and save the new `last_repo`.
3. Ask whether they want to carry the current design request over to the new repo or start a new one, unless it's obvious.

**Get the code through the connector.** Mockups must be built from the real code, so you need a current copy. Assume they don't have one:

- If `repo_paths` has a folder for this repo and it still exists, bring it up to date: `git -C <path> fetch --quiet` then `git -C <path> pull --ff-only --quiet`. If the pull refuses (local changes, a different branch), don't force anything. Use the copy as it is and mention that in one line. If git says it isn't authorized, re-attach the repo through the connector (next bullet) and retry.
- Otherwise get it with the **GitHub connector**. Attach or add the repo with read access (for example an `add_repo` tool), then run the clone command it returns, pointing it at `<storage_dir>/repos/<owner>__<name>`. If the tool says the clone needs registering afterward (for example `register_repo_root`), do that too. If the connector can only read files (no clone), download the parts you need for grounding (the target screen and its folder, shared components, stylesheets, theme files) into that same folder, keeping their paths. Use `--depth 1` for very large repos. Tell them it can take a minute the first time.
- On the `gh-cli` backup only: `gh repo clone owner/name <path>`.
- If the connector refuses access, relay its reason in one sentence (often the org hasn't allowed the GitHub app for that repo) and offer to pick another repo.
- If they say they already have the code on their computer, use that folder instead and save it in `repo_paths`.

Treat this copy as **read-only reference**. Mockups never edit the repo's files, so nothing in their real codebase can break and no shared component gets restyled by accident.

### Step 5: Understand the request and the code (every run)

The design request is whatever they asked for when this skill was triggered. If there was no real request (just "start a design session"), ask: "What would you like to mock up?" If they mention a file (a client's HTML mockup, a screenshot), find it and use it as input. If the request is ambiguous about which screen (an app often has several "dashboards" for different kinds of users), check the code first, then ask with the real choices.

If they want to continue earlier work ("change the Needs attention row in option 3"), pull the mockups repo, find the existing session folder (theirs or a teammate's) and its documents, read them, and go straight to Step 7.

Read `preferences.md` and keep it in mind for everything that follows. You may look at earlier sessions for the same app as reference (for example, to see what was already decided for related screens), but build this session's understanding from the code and write its documents fresh.

Then ground yourself in the repo. This is what makes the mockups worth having:

1. **Find the real screen.** Locate the page, view, or component the request is about (search for its name, its route, its title text). Read it and its controller/data model so you know every field, action, filter, button, modal, and state it supports today.
2. **Write the feature inventory.** List every existing capability of that screen in plain language, with the source file for each. Every option you build must keep every item on this list (or say clearly where it moved). Losing a feature in a redesign is the worst outcome for the people who use the screen every day.
3. **Find the visual system.** The real stylesheets, theme variables, fonts, icon set, and the shared components the screen uses (grids, buttons, dialogs, form controls, headers). If users can pick themes, note them all.
4. **Check what's shared.** For each shared component, search for where else it's used. Mark it *shared* if other screens use it. In the mockups, a shared component may be arranged differently, but don't change how the component itself looks. If an option needs a different look for one, make it a page-specific variant, and log it in `cross-page-impacts.md` so a developer knows it must not change the shared version.
5. **Note who uses it and how.** Who uses this screen, how often, how much data they handle. If the code or request makes it clear (for example, operators processing many clients at once), design for that: density, scanning, bulk actions, keyboard use.

Write these findings straight into this session's documents: the inventory and source files into `developer-notes.md`; tokens and shared components into `DESIGN.md`; product facts into `PRODUCT.md`. All four documents live in the session folder.

### Step 6: Build the options (every new mockup session)

Set up the folders inside the mockups repo:

1. **App folder** (first time for this app only): create `<mockups_path>/<app-name>/`, named after the code repo (for example `web-app`). It only groups session folders and never holds documents of its own.
2. **Session folder** (every new session): create `<mockups_path>/<app-name>/<YYYY-MM-DD>-<short-topic>/`. Add `-2`, `-3` if that folder already exists for other work, including a teammate's that arrived with the last pull (see "More than one request at a time"). Create all four documents inside it.

**How many options.** Build **three** by default. If the user asks for a different number ("give me five", "just two"), build that many for this session; above six, check once whether they really want that many, because quality drops and comparison gets hard. Apply the same rule to variants in Step 7: three each time unless they ask for another number. If they ask for the same different number in several sessions, note it in `preferences.md` and offer it in one line next time ("Three options, or five like last time?"), but keep three as the default unless they tell you to change it.

Build the options as standalone HTML pages that open in any browser without a server or build step:

- `option-1.html` … `option-N.html`
- `index.html`: a hub showing every option as tabs, each with its one-sentence idea
- `assets/`: this session's own copies of the repo's real CSS values, fonts and icons, plus the scripts and sample data its options share (copied into the folder, never linked to the repo, another session or websites, so the pages work offline and on their own)

Each option takes a genuinely different direction: for example, one that stays close to today's layout and polishes it, one that reorganizes around the main task, and one bolder rethink (more options add more distinct directions, not small tweaks). Before writing them, give each a one-sentence idea and make sure they don't rhyme. Use realistic sample data that fits the domain, never lorem ipsum. Include the full feature inventory in every option. Recreate the app's surrounding chrome (header, sidebar) unchanged so the options are judged in context. Anything new that the current screen doesn't have should be labeled visibly in the mockup ("New to this page") and listed in `developer-notes.md` as needing backend work.

If an Impeccable command fits building the options (its new-work or shape flow), use it. Load the `impeccable` skill with a prompt that includes the request, the documents, the directions, the number of options, and the rule that the repo is read-only. Otherwise build them yourself following that skill's craft guidance. Look at each page once rendered (a screenshot tool if you have one) and fix anything broken before showing it.

Before moving on, check the folder really is self-contained: search its HTML, CSS and JS for `../`, absolute paths and `http` links, and fix any you find by copying the file in. Then do the first full document pass (see "When to update them") and commit.

### Step 7: Iterate in Impeccable's live session (always first)

The mockups are **always** presented and iterated in Impeccable's live session. That is the product: the person sees the real pages in their browser, clicks the part they want changed, and picks from alternatives. Don't show the options any other way first (no hosted page, no file to download, no screenshots, no "here are the options, what do you think?" in chat), and don't ask whether they'd like a live session. Start it as soon as the options are built (and when they come back to continue earlier work).

**Check for another live session first, every time.** Follow "More than one request at a time": if another chat owns the live view, ask the person whether to end it, and act on their answer (end it and go live here, or wait for **go live**). Otherwise write your claim, then start.

**Start the live session.** Invoke the `impeccable` skill with arguments like:

> live: Mockup session in `<session folder>`. Boot live with `--target <session folder>` so it is the project root (static HTML, no dev server; target `index.html` and the option pages; keep all live setup inside this folder). Grounded in the repo at `<repo path>` (read-only: never edit files there). Read this session's PRODUCT.md, DESIGN.md, developer-notes.md and cross-page-impacts.md, all inside the session folder. Offer <N, default 3> variants. User preferences: <short summary of preferences.md>.

Impeccable handles serving the page and opening the browser. When the page is open, tell the person in two or three short lines: the address, "click anything you'd like to change, describe what you want, then press Go", and that each Go gives them three alternatives (or the number they asked for).

**If it doesn't start, fix it before giving up.** Live mode failing to start is a problem to solve, not a cue to switch modes:

1. Read the error and do what it says (missing config for static pages, a port in use, the browser not opening, a missing dependency). Let Impeccable's own setup and doctor commands fix what they can.
2. If Impeccable isn't installed or isn't loaded, install or enable it (Step 1). If it needs a restart of Claude Code to load, tell the person that one thing, and save state so the next run goes straight to the live session.
3. Try to start the live session again. Make two real attempts with a fix in between before you conclude it can't work.

**While the live session runs**, keep all iteration there. If the person types a change request in chat instead of clicking, make the change through the live session (or apply it to the page so the open browser shows it) and remind them, once, that they can click the part directly. Each time they accept a variant, run the document update from "When to update them" before you do anything else. Impeccable won't do it for you.

**Fallback only: review mode.** Use it only when the live session truly can't run, and say why in one sentence (for example: "Live editing needs Claude Code on your computer, and this is a regular Claude chat, so I'll show the options as a page and take changes in words."). Valid reasons:

- you're not running in Claude Code on the person's computer (a regular Claude chat or a cloud session the person's browser can't reach);
- Impeccable can't be installed or loaded here and the person can't restart right now;
- the live session still fails after the two fix-and-retry attempts above.

Not valid reasons: it would be quicker, the options are simple, or you already have a page tool. Record the reason in `developer-notes.md`, and next time try the live session first again.

Review mode is the same loop, driven by words instead of clicks:

1. **Show the options.** Use the best viewer available: a private hosted page if you have an artifact/page publishing tool (that's easiest to open and share), otherwise send `index.html` as a file, or give the plain folder path so they can double-click it.
2. **Take change requests in words.** Tell them once: "Tell me which option and which part, and what you'd like, for example: 'option 3, the top row, make it calmer'." If a request is vague, ask one short question naming the likely part.
3. **Make variants.** For each request, build three variants (or the number they asked for) of that part only, side by side on one comparison page in the session folder (`variants-<part>-<n>.html`), each with a one-line description. Show it the same way as step 1.
4. **Apply the pick.** When they choose, apply it to the option page, delete or archive the unused variants, run the document update, commit, and show the updated option.
5. If the problem that blocked the live session gets fixed (they open Claude Code, restart it, or the error clears), switch back to the live session with the current pages.

### Step 8: Learn their preferences (during and after the session)

Watch for signals about taste and working style, and record them in `preferences.md` as short dated lines:

- Which option or variant they picked, and what made it different (denser, calmer, card-based, etc.)
- What they rejected and why, if they said
- Things they said outright ("I hate modals", "the client likes big numbers", "keep the left nav")
- How they like to work (wants fewer questions, wants a one-line summary of each option, often asks for more options, prefers to see mobile too)

Record what they said or chose, not your theories about them. When something comes up again, merge it into a single stronger line rather than adding duplicates. Keep the file under about 60 lines by merging older entries. Group by repo or project when a preference is clearly specific to one (one client may love density while another doesn't), and keep general preferences at the top.

Use these preferences from the next session onward: let them shape the directions in Step 6. Still keep at least one option that tries something they haven't seen, so they don't get stuck in a rut.

### Step 9: Wrap up

When they end the session or switch repos (if they just go quiet, leave the live page running; Impeccable pauses on its own, and the claim goes stale after 30 minutes):

1. Do the final document pass and the freshness check (see "When to update them"), then commit and push. If the push can't happen yet, say so plainly: their work is saved on this computer and waiting to go to GitHub.
2. End the live session cleanly (Impeccable's live cleanup), then delete your live claim so another request can go live.
3. If `storage_pending` is set, try the chosen folder again and move everything if it now works.
4. Give them a short summary:
   - Where the mockups and documents are saved: the folder on this computer and the GitHub repo (with a link to the session folder on GitHub)
   - Which option or changes they settled on
   - Any new or open entries in `cross-page-impacts.md`, in one line each
   - Anything still undecided

## Things that go wrong, and what to do

- **Impeccable command fails**: run its doctor or status command, fix what it reports, and try again. For the live session, follow the fix-and-retry steps in Step 7; only after those fail, use the review-mode fallback and tell them why in one sentence.
- **Save folder can't be written**: follow the fallback in Step 3. Never lose work because of it.
- **Sign-in expired or repo access denied**: set `github_ready: false`, redo Step 2, retry once. If a specific repo is denied, say so and offer to pick another.
- **Can't find the screen in the code**: show the two or three closest matches and ask which one they mean. Don't guess silently, because grounding in the wrong screen wastes the whole session.
- **The request is about a brand-new screen**: there's nothing to inventory, so ground the mockups in the app's shared components, styles and nearby screens instead, and say so in `developer-notes.md`.
- **Two requests reach the live view at once, or clicks land in the wrong session**: stop and check the live claim and `live-status`. Ask the person which one to keep live (as in "More than one request at a time"), end the other one cleanly, and re-run the document update for any change that may have been applied to the wrong pages.
- **GitHub push or pull fails**: follow "Keeping GitHub and the computer in step". Never force-push and never lose local work; keep it committed locally and retry.
- **A document fell behind** (you notice notes that don't match the pages): stop, bring it up to date from the pages and the change log, then carry on.
