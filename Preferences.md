# Preferences

Open them from the Greasemonkey toolbar menu (**Greasemonkey Preferences...**), or from **Options** on Greasemonkey's row in the Add-ons Manager. The window has two tabs: **General** and **Advanced**. Changes apply when you press **OK**.

Each setting is listed below with its default and the [hidden setting](Hidden-settings) it changes, for those who prefer `about:config`.

## General

### Updates

| Setting | Default | What it does |
|---------|---------|--------------|
| **Check for script updates every *N* day(s)** | 1 | How often Greasemonkey looks for new versions of your scripts. **0** turns scheduled checks off; you can still check by hand. **Check now** checks every script at once. *(`update.intervalDays`)* |
| **Require secure updates** | on | Scripts update only from `https://` addresses. A script whose update address is `http://` is not updated, since its new version could be swapped on the way. *(`requireSecureUpdates`)* |
| **Disabled scripts are checked for automatic updates** | off | Also look for updates of scripts you have switched off. *(`requireDisabledScriptsUpdates`)* |
| **Require timeout updates** · *N* Seconds | on · 45 | Give up on an update check that gets no answer within *N* seconds (1–60), so a slow site can't hold up the others. *(`requireTimeoutUpdates`, `timeoutUpdatesInSeconds`)* |
| **Enable Pale Moon Sync for User Scripts** | on | Send your scripts (and, if you turn it on in `about:config`, their stored values) through the browser's Sync to your other devices. *(`sync.enabled`)* |

Whatever is set here, a script never updates without your consent, and **Update Now** asks before overwriting edits you made to it.

### Editor

Which program opens a script when you press **Edit**.

- **Use Default Editor** — the browser's built-in Scratchpad (see [Scratchpad](#scratchpad) below).
- **Browse for Editor Program** — any text or code editor on your computer. Greasemonkey notices your saves straight away.

### Global Excludes

Addresses where **no** script runs, whatever the scripts' own rules say. **Add**, **Edit** and **Remove** patterns in the list; `*` is a wildcard, as in `@exclude` (for example `https://bank.example/*`). *(`globalExcludes`)*

### New script template

The text a new script starts with (**New...** › **Create new userscript** in the Add-ons Manager, or **New User Script...** in the toolbar menu). These placeholders are filled in:

| Placeholder | Becomes |
|-------------|---------|
| `%name%` | "New User Script *N*" |
| `%namespace%` | "Greasemonkey" |
| `%include%` | the address of the tab you were on |
| `%exclude%`, `%description%` | empty |

**Remove unused lines** drops the template's `@description` and `@exclude` lines, which a new script leaves empty. *(`newScript.template`, `newScript.removeUnused`)*

## Advanced

### Notifications

| Setting | Default | What it does |
|---------|---------|--------------|
| **Notify script updates** | on | Show a message after a script updates. Its **Never show this again** button turns this off too. *(`notification.muted.script.updated`, the other way round)* |

### Toolbar button

| Setting | Default | What it does |
|---------|---------|--------------|
| **Reload current tab after switching on/off a script from menu** | off | As in Violentmonkey: switching a script (or Greasemonkey itself) on or off from the toolbar menu reloads the tab, so the change shows at once. *(`toolbarMenu.autoReload`)* |
| **Disabled scripts:** show / group / hide | show | How the toolbar menu lists the page's disabled scripts: among the others, in a group after the enabled ones, or not at all. *(`toolbarMenu.disabledScripts`)* |
| **Badge:** | number of unique running scripts | The number on the toolbar button: how many scripts ran on the tab. *Unique* counts each script once; *number of running scripts* counts it once per frame it ran in; *none* hides the badge. *(`toolbarBadge.show`)* |
| **Color:** | red (#d90000) | The badge's colour; its figures turn black or white to stay readable. *(`toolbarBadge.color`)* |

### Script APIs

| Setting | Default | What it does |
|---------|---------|--------------|
| **Injection mode:** content / page | page | Where scripts that use GM APIs run, unless their own setting says otherwise. See [Injection modes](Injection-modes). *(`injectInto.default`)* |
| **Allow GM_cookie to access HTTP-only cookies** | off | Lets `GM_cookie` read and change cookies marked HTTP-only, which pages' own scripts can't see. It only applies to scripts whose Options also allow it, so both must say yes. Use with care: those cookies often hold your logins. *(`api.GM_cookie.exposeHttpOnly`)* |
| **Use browser download API** | off | How `GM_download` saves files. **Off**: like any other download, into the browser's download folder, or asking where if the browser is set to ask. **On**: straight into the downloads folder, with subfolders allowed and progress in the Downloads window, as in Violentmonkey. *(`api.GM_download.browserApi`)* |

### Scratchpad

| Setting | Default | What it does |
|---------|---------|--------------|
| **Enhance the Scratchpad editor** | on | When Scratchpad edits a user script: the script's name in the title, a summary of its metadata above the code, hints as you type, its warnings when you save, and **Options**, **View** and **Open Folder** buttons. Unticked, Scratchpad is as it always was. Applies to Scratchpad windows opened afterwards. *(`scratchpad.enhanced`)* |

#### What "Enhance the Scratchpad editor" adds

- **Title:** the script's name and version, instead of the file's full path.
- **Toolbar:** **Options** (the script's Options window), **View** (the saved script, read-only, in a browser tab), **Open Folder** (the script's folder), and **Metadata**, which shows or hides the summary. A new script gets the first three after its first save, which installs it.
- **Metadata summary** above the code: where the script runs and doesn't, when (`@run-at`, `@noframes`), its `@grant` and `@connect`, the files it loads, and the parser's warnings and errors. It follows your typing; click a row to jump to its line.
- **Hints as you type:** the metadata keywords after `// @`; the values of `@grant`, `@run-at` and `@inject-into`; and the GM API names after `GM_` or `GM.` in the code. **Ctrl+Space** is still Scratchpad's own completion.
- **Warnings on save:** a save goes ahead even when some lines are ignored (an `@match` without a path, say), and Scratchpad's bar says which.
- **Pretty Print** is hidden, as it would reformat the metadata block too.

Scratchpad's colours are its own: the Developer Tools theme (`devtools.theme`: `light`, `dark` or `firebug`).

Whatever this setting, Greasemonkey always hides Scratchpad's **Run**, **Inspect** and **Display** for a user script, and checks each save: a new script is installed by its first good save, and a save that would give a script another installed script's `@name` and `@namespace` is refused.
