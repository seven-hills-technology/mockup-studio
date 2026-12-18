# Mockup Studio for Claude Code

This repository is a Claude Code **plugin marketplace**. It currently offers one plugin:

- **mockup-studio**: a one-step launcher for repo-grounded UI mockups. It handles setup, builds three (or more) options, runs live or review-mode iteration, and keeps DESIGN.md, developer notes and cross-page impacts up to date. Installing it also installs **impeccable** (Paul Bakaus's design plugin) automatically.

---

## For the client: one-time setup (about 5 minutes)

You need the **Claude desktop app**, signed in, with the **Code** tab.

### 1. Install Mockup Studio

Open the **Code** tab, start a session in any folder, and type this into the prompt box exactly:

```
/plugin marketplace add https://github.com/seven-hills-technology/mockup-studio.git
```

Then type `/plugin`, open the **Marketplaces** tab, select **mockup-studio**, and install the **mockup-studio** plugin. Choose to install it for yourself (this computer) if you're asked. Impeccable installs along with it.

If that doesn't work, check these in order:

- **An error about git or cloning:** install Git for Windows from https://git-scm.com/download/win, restart the Claude desktop app, and try again.
- **The command isn't recognized:** use a terminal once instead (Windows: PowerShell; Mac: Terminal):

  ```
  claude plugin marketplace add https://github.com/seven-hills-technology/mockup-studio.git
  claude plugin install mockup-studio@mockup-studio
  ```

  If `claude` isn't found, install Claude Code first from https://code.claude.com, then run the lines again. The terminal and the desktop app share the same plugin settings, so the plugin shows up in the desktop Code tab after a restart.

### 2. Turn on automatic updates

In a Code tab session, type `/plugin`, open the **Marketplaces** tab, select **mockup-studio**, and turn **auto-update** on. Updates then arrive on their own. If you skip this step, Mockup Studio still checks for updates itself about once a day.

### 3. Use it

In a Code tab session, describe what you want, for example:

> Mock up a cleaner version of the orders page

or type `/mockup-studio:mockup-studio` followed by your request. The first run walks you through the rest of setup (GitHub sign-in, where to save files).

### Updating by hand

In `/plugin` → **Marketplaces** → **mockup-studio**, choose **Update marketplace**. Or in a terminal:

```
claude plugin marketplace update mockup-studio
claude plugin update mockup-studio@mockup-studio
```

New versions load in your next session (or type `/reload-plugins`).

---

## For maintainers

- The skill lives at `plugins/mockup-studio/skills/mockup-studio/SKILL.md`. Edit it, commit, and push to the default branch. That's a release.
- **Leave `version` out** of `plugins/mockup-studio/.claude-plugin/plugin.json` and of the marketplace entry. Clients then receive every pushed commit. If you add a `version`, you must bump it on every release, or clients will stay on the old copy.
- Before pushing, run `claude plugin validate .` from the repo root. The warning about the missing `version` is expected.
- `impeccable` comes from `https://github.com/pbakaus/impeccable.git` (the `plugin/` folder) and follows its author's releases. To hold it on a known-good release, add `"ref": "<tag>"` to its `source` in `.claude-plugin/marketplace.json`.
- Don't rename the marketplace (`mockup-studio`) or the plugin (`mockup-studio`): existing installs and the skill's self-update step depend on those names.
- If the repo is **private**, every client computer needs GitHub credentials stored for git (`gh auth login`, then `gh auth setup-git`), and read access to the repo. A **public** repo needs neither. The skill contains no secrets.
